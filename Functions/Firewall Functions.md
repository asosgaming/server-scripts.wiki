This section contains functions to manage the firewall on a server. The functions allow you to check the status of the firewall, manage firewall zones, and handle ports, protocols, and services associated with those zones.
  
### If firewall is active
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Active}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ the\ firewall\ is\ active.}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### If firewall is inactive
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Inactive}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ the\ firewall\ is\ inactive.}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### If firewall is running
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Running}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ the\ firewall\ is\ running.}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### If a service is active
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Service}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ a\ specific\ service\ is\ active\ in\ the\ firewall.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}service\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### List all services
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Services}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Get\ all\ services\ associated\ with\ the\ firewall.}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Create a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Create}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Create\ a\ new\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Delete a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Delete}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Delete\ a\ specific\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Add an interface to a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Interface}{\color{#ffffff}:}{\color{#e11dbd}Add}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Add\ an\ interface\ to\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ interface}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Delete an interface from a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Interface}{\color{#ffffff}:}{\color{#e11dbd}Delete}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Delete\ an\ interface\ from\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ interface}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Check if interface in zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Interface}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ an\ interface\ is\ associated\ with\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ interface}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### List all interfaces in a zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Interfaces}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Get\ all\ interfaces\ associated\ with\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Add a port to a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Port}{\color{#ffffff}:}{\color{#e11dbd}Add}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Add\ a\ port\ to\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ port}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Delete a port from a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Port}{\color{#ffffff}:}{\color{#e11dbd}Delete}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Delete\ a\ port\ from\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ port}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### List all ports in a zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Ports}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Get\ all\ ports\ associated\ with\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Add a protocol to a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Protocol}{\color{#ffffff}:}{\color{#e11dbd}Add}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Add\ a\ protocol\ to\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ protocol}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Delete a protocol from a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Protocol}{\color{#ffffff}:}{\color{#e11dbd}Delete}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Delete\ a\ protocol\ from\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ protocol}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### List all protocols in a zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Protocols}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}List\ all\ protocols\ associated\ with\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Add a service to a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Service}{\color{#ffffff}:}{\color{#e11dbd}Add}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Add\ a\ service\ to\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ service}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Delete a service from a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Service}{\color{#ffffff}:}{\color{#e11dbd}Delete}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Delete\ a\ service\ from\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ service}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### If a service is in a zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Service}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ a\ specific\ service\ exists\ in\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ service}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### List all services in a zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Services}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Get\ all\ services\ associated\ with\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Add a source to a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Source}{\color{#ffffff}:}{\color{#e11dbd}Add}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Add\ a\ source\ to\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ source}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Delete a source from a firewall zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Source}{\color{#ffffff}:}{\color{#e11dbd}Delete}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Delete\ a\ source\ from\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ source}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Check if a source is in a zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Source}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ a\ source\ is\ associated\ with\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ source}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### Target a source in a zone
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}{\color{#ffffff}:}{\color{#e11dbd}Target}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Set\ or\ get\ the\ target\ of\ a\ firewall\ zone.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}\ {\color{#ffffff}<}{\color{#9f790f}zone\ target}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### If zone exists
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zone}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Check\ if\ a\ specific\ firewall\ zone\ exists.}$  
${\color{#008aac}Arguments}{\color{#ffffff}:}$
${\color{#ffffff}<}{\color{#9f790f}zone\ name}{\color{#ffffff}>}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### If zone is active
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zones}{\color{#ffffff}:}{\color{#e11dbd}Active}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Get\ all\ active\ firewall\ zones.}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
### List all firewall zones
---
${\color{#008aac}Function}{\color{#ffffff}:}$
${\color{#e11dbd}Firewall}{\color{#ffffff}:}{\color{#e11dbd}Zones}$  
${\color{#008aac}Description}{\color{#ffffff}:}$
${\color{#168046}Get\ all\ firewall\ zones.}$  
${\color{#008aac}Usage}{\color{#ffffff}:}$  
