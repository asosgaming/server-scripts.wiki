This section contains functions to manage the firewall on a server. The functions allow you to check the status of the firewall, manage firewall zones, and handle ports, protocols, and services associated with those zones.
  
### If firewall is active
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Active}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if the firewall is active.}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### If firewall is inactive
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Inactive}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if the firewall is inactive.}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### If firewall is running
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Running}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if the firewall is running.}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### If a service is active
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Service}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if a specific service is active in the firewall.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{service name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### List all services
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Services}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Get all services associated with the firewall.}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Create a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Create}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Create a new firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Delete a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Delete}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Delete a specific firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Add an interface to a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Interface}\color{#ffffff}\text{:}\color{#e11dbd}\text{Add}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Add an interface to a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone interface}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Delete an interface from a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Interface}\color{#ffffff}\text{:}\color{#e11dbd}\text{Delete}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Delete an interface from a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone interface}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Check if interface in zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Interface}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if an interface is associated with a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone interface}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### List all interfaces in a zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Interfaces}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Get all interfaces associated with a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Add a port to a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Port}\color{#ffffff}\text{:}\color{#e11dbd}\text{Add}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Add a port to a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone port}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Delete a port from a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Port}\color{#ffffff}\text{:}\color{#e11dbd}\text{Delete}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Delete a port from a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone port}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### List all ports in a zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Ports}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Get all ports associated with a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Add a protocol to a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Protocol}\color{#ffffff}\text{:}\color{#e11dbd}\text{Add}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Add a protocol to a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone protocol}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Delete a protocol from a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Protocol}\color{#ffffff}\text{:}\color{#e11dbd}\text{Delete}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Delete a protocol from a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone protocol}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### List all protocols in a zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Protocols}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{List all protocols associated with a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Add a service to a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Service}\color{#ffffff}\text{:}\color{#e11dbd}\text{Add}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Add a service to a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone service}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Delete a service from a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Service}\color{#ffffff}\text{:}\color{#e11dbd}\text{Delete}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Delete a service from a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone service}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### If a service is in a zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Service}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if a specific service exists in a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone service}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### List all services in a zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Services}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Get all services associated with a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Add a source to a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Source}\color{#ffffff}\text{:}\color{#e11dbd}\text{Add}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Add a source to a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone source}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Delete a source from a firewall zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Source}\color{#ffffff}\text{:}\color{#e11dbd}\text{Delete}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Delete a source from a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone source}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Check if a source is in a zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Source}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if a source is associated with a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone source}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### Target a source in a zone
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}\color{#ffffff}\text{:}\color{#e11dbd}\text{Target}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Set or get the target of a firewall zone.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}} {\color{#ffffff}\text{<}\color{#9f790f}\text{zone target}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### If zone exists
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zone}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Check if a specific firewall zone exists.}}$  
${\color{#008aac}\text{Arguments}\color{#ffffff}\text{:}}$
${\color{#ffffff}\text{<}\color{#9f790f}\text{zone name}\color{#ffffff}\text{>}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### If zone is active
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zones}\color{#ffffff}\text{:}\color{#e11dbd}\text{Active}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Get all active firewall zones.}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
### List all firewall zones
---
${\color{#008aac}\text{Function}\color{#ffffff}\text{:}}$
${\color{#e11dbd}\text{Firewall}\color{#ffffff}\text{:}\color{#e11dbd}\text{Zones}}$  
${\color{#008aac}\text{Description}\color{#ffffff}\text{:}}$
${\color{#168046}\text{Get all firewall zones.}}$  
${\color{#008aac}\text{Usage}\color{#ffffff}\text{:}}$  
