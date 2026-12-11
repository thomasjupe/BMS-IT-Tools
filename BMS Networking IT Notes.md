**********************************
//Harddrive Cleanups
**********************************
sfc/scannow
DISM/Online/Cleanup-Image/RestoreHealth

**********************************
//Displays protocol statistics and current TCP/IP network connections. Good for getting 
**********************************
netstat -ano
//details:
///NETSTAT [-a] [-b] [-e] [-f] [-i] [-n] [-o] [-p proto] [-r] [-s] [-t] [-x] [-y] [interval]

  -a            Displays all connections and listening ports.
  -b            Displays the executable involved in creating each connection or
                listening port. In some cases well-known executables host
                multiple independent components, and in these cases the
                sequence of components involved in creating the connection
                or listening port is displayed. In this case the executable
                name is in [] at the bottom, on top is the component it called,
                and so forth until TCP/IP was reached. Note that this option
                can be time-consuming and will fail unless you have sufficient
                permissions.
  -c            Displays a list of processes sorted by the number of TCP or UDP
                ports currently consumed.
  -d            Displays DSCP value assocated with each connection.
  -e            Displays Ethernet statistics. This may be combined with the -s
                option.
  -f            Displays Fully Qualified Domain Names (FQDN) for foreign
                addresses.
  -i            Displays the time spent by a TCP connection in its current state.
  -n            Displays addresses and port numbers in numerical form.
  -o            Displays the owning process ID associated with each connection.
  -p proto      Shows connections for the protocol specified by proto; proto
                may be any of: TCP, UDP, TCPv6, or UDPv6.  If used with the -s
                option to display per-protocol statistics, proto may be any of:
                IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, or UDPv6.
  -q            Displays all connections, listening ports, and bound
                nonlistening TCP ports. Bound nonlistening ports may or may not
                be associated with an active connection.
  -r            Displays the routing table.
  -s            Displays per-protocol statistics.  By default, statistics are
                shown for IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, and UDPv6;
                the -p option may be used to specify a subset of the default.
  -t            Displays the current connection offload state.
  -x            Displays NetworkDirect connections, listeners, and shared
                endpoints.
  -y            Displays the TCP connection template for all connections.
                Cannot be combined with the other options.
  interval      Redisplays selected statistics, pausing interval seconds
                between each display.  Press CTRL+C to stop redisplaying
                statistics.  If omitted, netstat will print the current
                configuration information once.
///
**********************************
//Find out user on computer and user groups, resolving platform credentials and permission levels on PCs 
**********************************
whoami
whoami -all
whoami -groups

WhoAmI has three ways of working:

Syntax 1:
    WHOAMI [/UPN | /FQDN | /LOGONID]

Syntax 2:
    WHOAMI { [/USER] [/GROUPS] [/CLAIMS] [/PRIV] } [/FO format] [/NH]

Syntax 3:
    WHOAMI /ALL [/FO format] [/NH]

Description:
    This utility can be used to get user name and group information
    along with the respective security identifiers (SID), claims,
    privileges, logon identifier (logon ID) for the current user
    on the local system. I.e. who is the current logged on user?
    If no switch is specified, tool displays the user name in NTLM
    format (domain\username).

Parameter List:
    /UPN                    Displays the user name in User Principal
                            Name (UPN) format.

    /FQDN                   Displays the user name in Fully Qualified
                            Distinguished Name (FQDN) format.

    /USER                   Displays information on the current user
                            along with the security identifier (SID).

    /GROUPS                 Displays group membership for current user,
                            type of account, security identifiers (SID)
                            and attributes.

    /CLAIMS                 Displays claims for current user,
                            including claim name, flags, type and values.

    /PRIV                   Displays security privileges of the current
                            user.

    /LOGONID                Displays the logon ID of the current user.

    /ALL                    Displays the current user name, groups
                            belonged to along with the security
                            identifiers (SID), claims and privileges for
                            the current user access token.

    /FO       format        Specifies the output format to be displayed.
                            Valid values are TABLE, LIST, CSV.
                            Column headings are not displayed with CSV
                            format. Default format is TABLE.

    /NH                     Specifies that the column header should not
                            be displayed in the output. This is
                            valid only for TABLE and CSV formats.

    /?                      Displays this help message.

Examples:
    WHOAMI
    WHOAMI /UPN
    WHOAMI /FQDN
    WHOAMI /LOGONID
    WHOAMI /USER
    WHOAMI /USER /FO LIST
    WHOAMI /USER /FO CSV
    WHOAMI /GROUPS
    WHOAMI /GROUPS /FO CSV /NH
    WHOAMI /CLAIMS
    WHOAMI /CLAIMS /FO LIST
    WHOAMI /PRIV
    WHOAMI /PRIV /FO TABLE
    WHOAMI /USER /GROUPS
    WHOAMI /USER /GROUPS /CLAIMS /PRIV
    WHOAMI /ALL
    WHOAMI /ALL /FO LIST
    WHOAMI /ALL /FO CSV /NH
    WHOAMI /?

**********************************
//Find out the MAC address of a device on a network
**********************************

Get-NetNeighbor -AddressFamily IPv4 -IPAddress [DEVICE IP ADDRESS] |
>>     Select-Object InterfaceAlias, IPAddress, LinkLayerAddress, State



| Brand / Platform | Primary OUI Prefix(es) | Notes & Chipset Variations |
| :--- | :--- | :--- |
| **Tridium (Niagara)** | `00:01:F0` | Standard for legacy JACE-600/700; JACE-8000/9000 often use Texas Instruments SoC OUIs (e.g., `50:65:83`, `98:5D:AD`). |
| **Trend Control Systems** | `00:40:FD`, `00:1F:F8` | Trend (Honeywell) IQ3/IQ4 controllers frequently use parent Honeywell OUIs (`00:40:FD`) or third-party Ethernet module prefixes. |
| **Distech Controls** | `38:F7:CD:A` | Registered as an MA-M block; older ECLYPSE or LonWorks/BACnet models may also show third-party Wi-Fi/Ethernet chip OUIs. |
| **Schneider Electric** | `00:00:54`, `00:04:17`, `00:11:00`, `9C:0E:51` | Covers EcoStruxure (SmartX/AS-P/AS-B), TAC, and Andover Continuum; `00:8D:F4:5` is also used on newer hardware. |
| **Siemens Building Tech** | `00:05:19`, `00:01:E3`, `00:0B:A3` | `00:05:19` is dedicated to Siemens Building Technologies (Desigo/PXC), while general Siemens AG prefixes appear on newer lines. |
| **Johnson Controls** | `00:10:8D` | Used across Metasys supervisory engines (NAE/NIE/SNE) and IP field controllers. |
| **Honeywell** | `00:40:FD`, `00:10:BF`, `00:20:4A` | Covers Centraline, ComfortPoint, and WEB-8000/CIPer controllers. |
| **Alerton** | `00:60:2D` | Assigned directly to Alerton Technologies for Compass/Ascent IP controllers. |
