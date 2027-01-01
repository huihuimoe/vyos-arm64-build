## vyos-1x
- wireless: T9844: write the configured WEP keys to hostapd.conf
   - PR: vyos/vyos-1x#5757
- smoketest: T9860: Add VPP reboot test profiles and state check
   - PR: vyos/vyos-1x#5756
- haproxy: T7304: add alpn to select HTTP/1.1 and/or HTTP/2
   - PR: vyos/vyos-1x#5760
- wireless: T9844: drop 32 hex digit WEP key from smoketest
   - PR: vyos/vyos-1x#5766
- wlb: T9697: migrate rule interfaces without interface-health
   - PR: vyos/vyos-1x#5762
- vpp: T9879: Show missing boot failure reasons in "show vpp status"
   - PR: vyos/vyos-1x#5763
- grub: T9923: stop signed GRUB from booting an attached install medium
   - PR: vyos/vyos-1x#5769
- pppoe: T9713: reject connect-on-demand with IPv6 address autoconf
   - PR: vyos/vyos-1x#5765
- pppoe-server: T9751: Support VLAN ranges on VPP interfaces
   - PR: vyos/vyos-1x#5707
- ethernet: T9610: allow disable-flow-control on i40e/ice again
   - PR: vyos/vyos-1x#5768
- interfaces: T9935: wwan: suppress mmcli output on bearer cleanup
   - PR: vyos/vyos-1x#5773
- vpp: T9911: Fix change and delete of teb and erspan GRE tunnels
   - PR: vyos/vyos-1x#5771
- interfaces: T9919: reduce commit cost of interfaces with many VLANs
   - PR: vyos/vyos-1x#5764
- haproxy: T9927: do not set "timeout tunnel" unless configured
   - PR: vyos/vyos-1x#5772
- image: T9403: preserve ownership of /config entries on image upgrade
   - PR: vyos/vyos-1x#5535
- tunnel: T9809: only change a tunnel when one of its options changed
   - PR: vyos/vyos-1x#5730
- tunnel: T9803: apply changed parameters to an existing ip6gre tunnel
   - PR: vyos/vyos-1x#5728
- op-mode: T9943: disable numparse in tabulate of show system image
   - PR: vyos/vyos-1x#5779


## vyos-build
- smoketest: T9860: Add VPP reboot test
   - PR: vyos/vyos-build#1408
- Kernel: T9914: use lightweight tags for Intel NIC driver versions
   - PR: vyos/vyos-build#1413
- haproxy: T9880: upgrade package to Debian version 3.0.35-1~bpo12+1
   - PR: vyos/vyos-build#1410
- build: T9915: remove leftover files from the assembled ISO image
   - PR: vyos/vyos-build#1412
- oci: T9894: remove CLI node for OpenVPN offload option (DCO)
   - PR: vyos/vyos-build#1409
- smoketest: T9923: boot the installed UEFI system with the ISO attached
   - PR: vyos/vyos-build#1414
- testsuite: T9403: check /config ownership survives an image upgrade
   - PR: vyos/vyos-build#1411
- Kernel: T9939: Update Linux Kernel to 6.18.71
   - PR: vyos/vyos-build#1415
- smoketest: T9942: strip charset and C0 control sequences from console log
   - PR: vyos/vyos-build#1416


