# Ocean Dashboard

An animated underwater map of a cybersecurity home lab. Each machine in the lab is a sea creature, and it swims in the zone for its network segment. Turn a machine on in the side list and its creature joins the water. Tap any creature to see its role, hostname and address.

**[Open the live dashboard](https://riversedge44.github.io/ocean-dashboard-/)**

![Ocean Dashboard screenshot](docs/screenshot.png)

## The zones

| Zone | Network segment |
|---|---|
| Shore | The main desktop (Lighthouse), which runs the SOC VMs |
| Open Sea | Home network: SIEMs, analysis tools and the outside attacker |
| Breakwater | The OPNsense firewall between the home network and the lab |
| Reef | VLAN 10: user workstations |
| Trench | VLAN 20: servers, the domain controller and honeypots |
| Shallows | VLAN 30: guest devices |
| Riptide | VLAN 66: the inside attacker and C2 server |
| Midnight Zone | Host-only: malware analysis with no way out |

Turning a host off (Atlantis, Lighthouse or Kraken) hides every VM that runs on it.

## Running it

It's one self-contained HTML file with no build step and no dependencies. Try it on the [live site](https://riversedge44.github.io/ocean-dashboard-/), open `index.html` in a browser, or serve the folder with any static file server.

Your toggles are saved in your own browser's local storage and go nowhere else.

## Notes

- All IP addresses are examples (`192.0.2.0/24` is a range reserved for documentation, and the VLANs use `10.0.x.x`). They don't describe a real network.
- The creatures are drawn in inline SVG, and the animation turns off when your system asks for reduced motion.
- To adapt it to your own lab, edit the `ZONES0` and `VMS` arrays near the top of the script.
