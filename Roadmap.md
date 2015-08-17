    0.3.X       0.4         0.5         0.6         0.7         1.0
    ----------- ----------- ----------- ----------- ----------- -----------
    ipset
    newgui (P)  ---------->
    nftables(T) ----------> ----------> ---------->
                drizones
                secenv
                openshift   ---------->
                            newctl
                            tui
                            trace
                                        interact
                                        ruletrans

(T) .. Technology preview (not active by default)  
(P) .. Partly done


See descriptions for the items in the list below.

# High Priority Items

## ipset support

ipset is a major feature to simplify the use of for example ip adress lists dramatically. A set could be used for zone bindings and also for rules in firewalld. Dozens, hundreds or thousands of rules for black and white listing could be replaced by one single rule in the firewall. This will also result in a speedup in the use and also processing of the firewall.

## nftables support

nftables is currently in development and will replace the existing {ip,ip6,arp,eb}tables framework at some point. nftables is providing a new packet filtering framework with new userspace utilities. There is also a compatibility layer for the existing {ip,ip6,arp,eb}tables utils, but it is not possible to be 100% compatible in all use cases to the old tools. nftables will be a bigger change for the users, because the tools and the syntax is new. firewalld could provide a smooth transition for the user to nftables.

The rich rule interface might be extended in the way that it is providing a similar interface as nftables with a very similar syntax. But this is not sorted out yet and might change over time still.

An other idea that came up was to make firewalld in version 2 the D-Bus interface for nftables with complete feature support.

## Security environments for zones (secenv)

To use or block local/private networks in zones (see [RHBZ#1115547](https://bugzilla.redhat.com/show_bug.cgi?id=1115547) for an example)

## Direct rules in zones (drizones) - ([RHBZ#1136801](https://bugzilla.redhat.com/show_bug.cgi?id=1136801))

Currently direct rules are global and there is no simple way to have direct rules within zones. Currently the creation of direct rules for use in a zone is not working all the time. It depends on the zone, if it is used from the start on or not for example. Zones and zone structures are only created in the kernel firewall part if they are used by source or interface binding.

## firewallctl (newctl)

A new firewall command line client is needed to simplify the maintainence of zones, services, etc. The current firewall-cmd has a strict separation of the runtime and permanent environment and it is not simply possible to do a change in the runtime and permanent environment without doing two calls. The behaviour of the current cli can not be modified, because it would break existing usage.

The goal is to have a new cli that is
* doing changes in the runtime and permanent environment
* has subcommands with help ([RHBZ#1147959](https://bugzilla.redhat.com/show_bug.cgi?id=1147959))
* extra options to do changes only in the runtime or permanent environment ([RHBZ#879832](https://bugzilla.redhat.com/show_bug.cgi?id=879832))

## firewalltui (tui)

A new tui for firewall maintenance for machines (servers) without a graphical interface or over a console connection.

## Recode of the gui tools using Qt (newgui)

There have been several chnages in Gtk that made the use of new Gtk versions painful. With the latest deprecations in Gtk there is a need to port the applet to another Gui toolkit, because elemental widgets like StatusIcon will be removed soon. The applet and the config tool are sharing some ccde therefore the migration of the config tool will reduce duplicated code.

* firewall-applet already ported to Qt (firewalld-0.3.14)

## OpenShift support

Make sure that OpenShift and firewalld play nicely together. Right now OpenShift proposes to use the old static firewall solution using lokkit.

## Rules for zone interaction (interact)

Needed for real dmz zone. The traffic that is allowed to pass from one zone to another. A requirement here is also the management of conntrack.
* https://lists.fedorahosted.org/pipermail/firewalld-users/2014-August/000210.html
* https://bugzilla.redhat.com/show_bug.cgi?id=1097960#c1

## Transactions for direct rule sets. (ruletrans)

Allow the addition, query and removal of several direct rules bound together in a single transaction. This simplifies the management of more complex rulesets of services for example.

## Statistics and tracing mode (trace)

Provide statistics on zone/rule use and a way to trace packet flow in the firewall. An example is: Why are packets dropped and where.

# Medium Priority Items

## D-Bus activation and saving state (dbact) ([RHBZ#876683](https://bugzilla.redhat.com/show_bug.cgi?id=876683))

Results of the D-Bus activation tests with firewalld: The mechanisms is working, but firewalld will not suspend as long as a consumer of the D-Bus interface of firewalld is active. To be more pecise: As long as there is a signal receiver for the firewalld D-Bus interface, firewalld will not suspend. This is the case for Network Manager, firewall-applet and also firewall-config. The will most likely also be the case with configuration using a Cockpit plugin.
Result: This feature is of limited use is most environments. 

## Learning mode

Analyze active connections, used ports, etc. and create rules accordingly.

## Service extension

Custom jumps/targets, metadata port information/dynamic ports
- direct rules do not really make sense here, collisions with direct rules in zones highly possible 

## Rich rule extension

More flexible rich rules with custom jumps/targets. The handling or source addresses has been added already with 0.3.14. The handling of source mac addresses is currently available as a preview in the source_mac branch.

## Complete user/application/service policy support (usrpol)

Lockdown whitelist provides a light weight version of policy support in firewalld right now. There is no way to grant or deny the use of features or settings per user or application.

The use of kdbus will help here to get more information about a sender/requester of information or changes over D-Bus. This information is limited with D-Bus in the current form and also not provided in a secure form.

# Low Priority Items

## Inheritance of zones and services (hierarchies) 

Inherit a zone from another and open additional services and ports etc in a simple way. This simplifies the creation of new zones.

## Metadata information (use case versus port numbers)

With metadata information it would be possible to define the use case of a port. This would make it possible to allow a use case without the knowledge of port numbers. Also this would help with services that are not using standard ports. But there is no way in applications/services to define the use case right now.

# Nice to have

## User space filtering (limited) 

Allow to add user space applications or services to do packet filtering. This requires to pass traffic to user space.
