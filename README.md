#Hegyvidék panzió halozata
a **panzio** halozatat *Coisco Packet Tracer-ben* raktuk ossze.

## Eszkozok
- R0: panzio
- R1: szolgaltato
- R2: kavezo
- [Cisco Packet Tracer](https://www.netacad.com/dashboard)
- ## Cisco
- | Halozat | Cím | Atjaro |
- | Recepció (vlan 10) | '192.168.10.0/24' | '192.168.10.1' |
- | Vendég (vlan 20) | '192.168.20.0/24' | '192.168.20.1' |
- | Szerver (vlan 30) | '192.168.30.0/24' | '192.168.30.1' |
- | Kávézó (vlan 40) | '192.168.40.0/24' | '192.168.40.1' |

- ## Nat beallitasok

...

access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface g0/2 overload

## Teendok
- [x] Pat a belso halozatoknak
- [x] statikus nat
- [ ] Vendeg wifi jelszo csere
