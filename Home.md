# Junos Automation Environments

This git repository contains two small environments composed of Ubuntu VMs and vSRX that can be used to learn Junos Automation. This content supports the [Juniper OpenLab](http://www.juniper.net/us/en/company/openlab/) Automation Building Blocks series.

## Demos

The following demos are included in the training and can be performed on the automation environment.

### NETCONF

Use an Ubuntu VM to communicate with the vSRX using raw Netconf over SSH.

1. From the vSRX, use the `| display xml rpc` to find the RPC call for obtaining the ge-0/0/0 interface information in terse format.

```bash
$ vagrant ssh vsrx
--- JUNOS 12.1X47-D15.4 built 2014-11-12 02:13:59 UTC
root@vsrx% cli
root@vsrx> show interfaces ge-0/0/0 terse
Interface               Admin Link Proto    Local                 Remote
ge-0/0/0                up    up
ge-0/0/0.0              up    up   inet     10.0.2.15/24

root@vsrx> show interfaces ge-0/0/0 terse | display xml rpc
<rpc-reply xmlns:junos="http://xml.juniper.net/junos/12.1X47/junos">
    <rpc>
        <get-interface-information>
                <terse/>
                <interface-name>ge-0/0/0</interface-name>
        </get-interface-information>
    </rpc>
    <cli>
        <banner></banner>
    </cli>
</rpc-reply>

root@vsrx>
```

2. From the Ubuntu VM, connect to the NETCONF subsystem on the vSRX over SSH and issue the RPC after the NETCONF HELLO.  After pushing 'Enter' to submit the RPC, an RPC reply should be sent back with the interface details.
```bash
$ vagrant ssh ubuntu
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.19.0-25-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

----------------------------------------------------------------
  Ubuntu 14.04.3 LTS                          built 2015-10-25
----------------------------------------------------------------
Last login: Mon Mar 13 15:14:18 2017 from 10.0.2.2
vagrant@ubuntu:~$ ssh vsrx -s netconf
<!-- No zombies were killed during the creation of this user interface -->
<!-- user root, class super-user -->
<hello>
  <capabilities>
    <capability>urn:ietf:params:xml:ns:netconf:base:1.0</capability>
    <capability>urn:ietf:params:xml:ns:netconf:capability:candidate:1.0</capability>
    <capability>urn:ietf:params:xml:ns:netconf:capability:confirmed-commit:1.0</capability>
    <capability>urn:ietf:params:xml:ns:netconf:capability:validate:1.0</capability>
    <capability>urn:ietf:params:xml:ns:netconf:capability:url:1.0?protocol=http,ftp,file</capability>
    <capability>http://xml.juniper.net/netconf/junos/1.0</capability>
    <capability>http://xml.juniper.net/dmi/system/1.0</capability>
  </capabilities>
  <session-id>2004</session-id>
</hello>
]]>]]>
<rpc>
    <get-interface-information>
            <terse/>
            <interface-name>ge-0/0/0</interface-name>
    </get-interface-information>
</rpc>

<rpc-reply xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" xmlns:junos="http://xml.juniper.net/junos/12.1X47/junos">
<interface-information xmlns="http://xml.juniper.net/junos/12.1X47/junos-interface" junos:style="terse">
<physical-interface>
    <name>
        ge-0/0/0
    </name>
    <admin-status>
        up
    </admin-status>
    <oper-status>
        up
    </oper-status>
    <logical-interface>
        <name>
            ge-0/0/0.0
        </name>
        <admin-status>
            up
        </admin-status>
        <oper-status>
            up
        </oper-status>
        <filter-information>
        </filter-information>
        <address-family>
            <address-family-name>
                inet
            </address-family-name>
            <interface-address>
                <ifa-local junos:emit="emit">
                    10.0.2.15/24
                </ifa-local>
            </interface-address>
        </address-family>
    </logical-interface>
</physical-interface>
</interface-information>
</rpc-reply>
]]>]]>
^C
vagrant@ubuntu:~$
```


