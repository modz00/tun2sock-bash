#!/usr/bin/env bash
set -euo pipefail

IFACE="eth0"
GW="192.168.100.1"
TUN_DEV="tun0"
TUN_ADDR="198.18.0.1/15"
TUN_GW="198.18.0.1"
TOR_UID="debian-tor"
TABLE_ID="100"
TUN_BIN="/usr/local/bin/tun2socks"

start_tun() {
  sudo systemctl start tor
  if ! ip link show "$TUN_DEV" >/dev/null 2>&1; then
    sudo ip tuntap add mode tun dev "$TUN_DEV"
    sudo ip addr add "$TUN_ADDR" dev "$TUN_DEV"
    sudo ip link set dev "$TUN_DEV" up
  fi

  sudo ip route replace default via "$GW" dev "$IFACE" table "$TABLE_ID"
  sudo iptables -t mangle -C OUTPUT -m owner --uid-owner "$TOR_UID" -j MARK --set-mark 1 2>/dev/null || \
    sudo iptables -t mangle -A OUTPUT -m owner --uid-owner "$TOR_UID" -j MARK --set-mark 1
  sudo ip rule show | grep -q "fwmark 0x1 lookup $TABLE_ID" || \
    sudo ip rule add fwmark 1 table "$TABLE_ID"

  sudo "$TUN_BIN" --device "$TUN_DEV" --proxy socks5://127.0.0.1:9050 --interface "$IFACE" &
  TUN_PID=$!

  cleanup() {
    stop_tun "$TUN_PID"
  }
  trap cleanup INT TERM EXIT

  sleep 1
  sudo ip route replace default via "$TUN_GW" dev "$TUN_DEV" metric 1
  echo "Tor tun2socks active. Press Ctrl+C to stop and restore."
  wait "$TUN_PID"
}

stop_tun() {
  local pid="${1:-}"
  if [[ -n "$pid" ]] && sudo kill -0 "$pid" 2>/dev/null; then
    sudo kill "$pid" 2>/dev/null || true
    wait "$pid" 2>/dev/null || true
  fi
  sudo pkill -f "$TUN_BIN --device $TUN_DEV" 2>/dev/null || true

  sudo ip route replace default via "$GW" dev "$IFACE" 2>/dev/null || true
  sudo ip link delete "$TUN_DEV" 2>/dev/null || true
  sudo ip rule del fwmark 1 table "$TABLE_ID" 2>/dev/null || true
  sudo iptables -t mangle -D OUTPUT -m owner --uid-owner "$TOR_UID" -j MARK --set-mark 1 2>/dev/null || true
  echo "Restored normal routing."
}

case "${1:-start}" in
  start) start_tun ;;
  stop)  stop_tun ;;
  *)     echo "Usage: $0 {start|stop}" ; exit 1 ;;
esac
