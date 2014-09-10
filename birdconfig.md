# Temporäre Seite zum gemeinsamen Entwickeln
**wird später (wenn fertig) in die config-Seiten verlegt**

Start mit der Hamburger config (http://wiki.freifunk.net/Freifunk_Hamburg/Gateway#bird6_routing_daemon) und langsames Anpassen an unsere Situation

## bird IPv4:
    #router id 10.207.0.56;  # lotuswurzel = wiesbaden1
    #router id 10.207.11.37;  # lotuswurzel = mainz11 ... noch zu reservieren

    table ffhh; # BGP Peerings
    table ibgp;
    table icvpn; # BGP Peerings (ICVPN)
    table freifunk; # Kernel table 560 (Routing from Freifunk networks)

    function is_freifunk_dn42() {
        return (net ~ [
            10.0.0.0/8{12,32},
            10.100.0.0/14,
            172.22.0.0/15+,
            172.31.0.0/16
            ]);
    }

    function is_freifunk() {
        return (net ~ [10.0.0.0/8+]);
    }

    function is_chaosvpn() {
        return (net ~ [172.31.0.0/16+]);
    }

    function is_self_nets() {
        return (net ~ [10.56.0.0/16+,
                       10.37.0.0/16+]);
    }

    function is_self() {
        ??? return (proto = "static_ffhh");
    }

    function is_dn42_aggregate() {
        return (net ~ [172.22.0.0/15{16,32}]);
    }

    filter ffhh_internal_export {
        if (proto = "dn42_aggregate_ffhh" || proto = "local_ffhh") then accept;
        if (source != RTS_BGP && proto != "pipe_icvpn") then reject; 
        if (proto ~ "bgp_ibgp_*") then reject;
        if (is_dn42_aggregate()) then reject;
        accept;
    }


    protocol pipe pipe_ffhh {
        peer table ffhh;
        import all;
        export none;
    };

    protocol pipe pipe_icvpn {
        table ffhh;
        peer table icvpn;
        export where is_self();
        import all;
        mode opaque;
    };

    protocol pipe pipe_freifunk {
        peer table freifunk;
        import none;
        export all;
    };

    protocol pipe pipe_ibgp {
        peer table ibgp;
        import all;
        export where !is_self_net();
        mode opaque;
    };

    protocol kernel kernel_master {
        scan time 20;
        import none;
        export filter {
            krt_prefsrc = 10.112.10.1;
            accept;
        };
    };

    protocol kernel kernel_freifunk {
        scan time 20;
        import none;
        export filter {
            krt_prefsrc = 10.112.10.1;
            accept;
        };
        table freifunk;
        device routes;
        kernel table 42;
    };

    # This pseudo-protocol watches all interface up/down events.
    protocol device {
        scan time 10;       # Scan interfaces every 10 seconds
    };

    protocol static unreachable_default {
        table freifunk;
        route 0.0.0.0/0 reject;
    };

    protocol static static_ffhh {
        table ffhh;
        route 10.112.0.0/16 reject;
    };

    protocol static local_ffhh {
        table ffhh;
        route 10.112.0.0/18 via "freifunk";
    };

    protocol static dn42_aggregate_ffhh {
        table ffhh;
        route 172.22.0.0/15 reject;
    };


    template bgp bgp_ibgp {
        local as 65112;
        table ibgp;
        import filter {
            preference = 99;
            accept;
        };
        export all;
        gateway direct;
        next hop self;
    };

    template bgp bgp_ic_wi {
        local 10.207.0.56 as 65036;
        router id 10.207.0.56;  # lotuswurzel = wiesbaden1
        table icvpn;
        import where (is_freifunk_dn42() && !is_self_net());
        export all;  # oder nur eigene???
        direct;
    };

    template bgp bgp_ic_mz from bgp_ic_wi {
        local 10.207.11.37 as 65037;
        router id 10.207.11.37;  # lotuswurzel = mainz11 ... noch zu reservieren
    };

    # P E E R I N G S
    # iBGP (siehe IPv6; ggf. eigenen Eintrag entfernen, falls von anderem gateway übernommen, bzw. neuen gateway )

    protocol bgp srv01 from bgp_ibgp {
        neighbor 10.112.1.1 as 65112;
    };

    protocol bgp hamburg01 from bgp_ibgp {
        neighbor 10.112.14.1 as 65112;
    };

    protocol bgp hamburg04 from bgp_ibgp {
        neighbor 10.112.8.1 as 65112;
    };

    protocol bgp hamburg05 from bgp_ibgp {
        neighbor 10.112.18.1 as 65112;
    };

    protocol bgp hamburg06 from bgp_ibgp {
        neighbor 10.112.20.1 as 65112;
    };

    protocol bgp hamburg07 from bgp_ibgp {
        neighbor 10.112.16.1 as 65112;
    };

    protocol bgp hamburg08 from bgp_ibgp {
        neighbor 10.112.22.1 as 65112;
    };

    # P E E R I N G S
    # eBGP (siehe IPv6)

    protocol bgp Augsburg1 from bgp_ic_wi {
        neighbor 10.207.0.17 as 65050;
    };
    protocol bgp Augsburg1 from bgp_ic_mz {
        neighbor 10.207.0.17 as 65050;
    };

    protocol bgp Augsburg2 from bgp_ic_wi {
        neighbor 10.207.0.177 as 65070;
    };
    protocol bgp Augsburg2 from bgp_ic_mz {
        neighbor 10.207.0.177 as 65070;
    };

    protocol bgp Aurich1 from bgp_ic_wi {
        neighbor 10.207.0.15 as 65047;
    };
    protocol bgp Aurich1 from bgp_ic_mz {
        neighbor 10.207.0.15 as 65047;
    };

    protocol bgp BadZwischenahn1 from bgp_ic_wi {
        neighbor 10.207.0.26 as 65512;
    };
    protocol bgp BadZwischenahn1 from bgp_ic_mz {
        neighbor 10.207.0.26 as 65512;
    };

    protocol bgp Bayreuth1 from bgp_ic_wi {
        neighbor 10.207.0.28 as 65025;
    };
    protocol bgp Bayreuth1 from bgp_ic_mz {
        neighbor 10.207.0.28 as 65025;
    };

    protocol bgp Berlin1 from bgp_ic_wi {
        neighbor 10.207.0.5 as 44194;
    };
    protocol bgp Berlin1 from bgp_ic_mz {
        neighbor 10.207.0.5 as 44194;
    };

    protocol bgp Bielefeld1 from bgp_ic_wi {
        neighbor 10.207.0.59 as 65529;
    };
    protocol bgp Bielefeld1 from bgp_ic_mz {
        neighbor 10.207.0.59 as 65529;
    };

    protocol bgp Bielefeld2 from bgp_ic_wi {
        neighbor 10.207.0.67 as 65529;
    };
    protocol bgp Bielefeld2 from bgp_ic_mz {
        neighbor 10.207.0.67 as 65529;
    };

    protocol bgp Chemnitz1 from bgp_ic_wi {
        neighbor 10.207.0.36 as 65053;
    };
    protocol bgp Chemnitz1 from bgp_ic_mz {
        neighbor 10.207.0.36 as 65053;
    };

    protocol bgp diac24_net from bgp_ic_wi {
        neighbor 10.207.2.0 as 64600;
    };
    protocol bgp diac24_net from bgp_ic_mz {
        neighbor 10.207.2.0 as 64600;
    };

    protocol bgp Dresden1 from bgp_ic_wi {
        neighbor 10.207.0.19 as 65051;
    };
    protocol bgp Dresden1 from bgp_ic_mz {
        neighbor 10.207.0.19 as 65051;
    };

    protocol bgp Franken1 from bgp_ic_wi {
        neighbor 10.207.0.23 as 65024;
    };
    protocol bgp Franken1 from bgp_ic_mz {
        neighbor 10.207.0.23 as 65024;
    };

    protocol bgp Franken2 from bgp_ic_wi {
        neighbor 10.207.0.24 as 65024;
    };
    protocol bgp Franken2 from bgp_ic_mz {
        neighbor 10.207.0.24 as 65024;
    };

    protocol bgp Franken3 from bgp_ic_wi {
        neighbor 10.207.0.31 as 65024;
    };
    protocol bgp Franken3 from bgp_ic_mz {
        neighbor 10.207.0.31 as 65024;
    };

    protocol bgp Frankfurt1 from bgp_ic_wi {
        neighbor 10.207.0.35 as 65026;
    };
    protocol bgp Frankfurt1 from bgp_ic_mz {
        neighbor 10.207.0.35 as 65026;
    };

    protocol bgp Freiburg1 from bgp_ic_wi {
        neighbor 10.207.0.21 as 65026;
    };
    protocol bgp Freiburg1 from bgp_ic_mz {
        neighbor 10.207.0.21 as 65026;
    };

    protocol bgp Gronau1 from bgp_ic_wi {
        neighbor 10.207.0.55 as 65526;
    };
    protocol bgp Gronau1 from bgp_ic_mz {
        neighbor 10.207.0.55 as 65526;
    };

    protocol bgp Gronau2 from bgp_ic_wi {
        neighbor 10.207.0.60 as 65526;
    };
    protocol bgp Gronau2 from bgp_ic_mz {
        neighbor 10.207.0.60 as 65526;
    };

    protocol bgp Grossdraxdorf from bgp_ic_wi {
        neighbor 10.207.0.25 as 65025;
    };
    protocol bgp Grossdraxdorf from bgp_ic_mz {
        neighbor 10.207.0.25 as 65025;
    };

    protocol bgp Halle1 from bgp_ic_wi {
        neighbor 10.207.0.13 as 65046;
    };
    protocol bgp Halle1 from bgp_ic_mz {
        neighbor 10.207.0.13 as 65046;
    };

    protocol bgp Halle2 from bgp_ic_wi {
        neighbor 10.207.0.14 as 65046;
    };
    protocol bgp Halle2 from bgp_ic_mz {
        neighbor 10.207.0.14 as 65046;
    };

    protocol bgp Hannover1 from bgp_ic_wi {
        neighbor 10.207.0.22 as 65511;
    };
    protocol bgp Hannover1 from bgp_ic_mz {
        neighbor 10.207.0.22 as 65511;
    };

    protocol bgp Jena1 from bgp_ic_wi {
        neighbor 10.207.0.33 as 65055;
    };
    protocol bgp Jena1 from bgp_ic_mz {
        neighbor 10.207.0.33 as 65055;
    };

    protocol bgp Jena2 from bgp_ic_wi {
        neighbor 10.207.0.66 as 65055;
    };
    protocol bgp Jena2 from bgp_ic_mz {
        neighbor 10.207.0.66 as 65055;
    };

    protocol bgp Kiel4 from bgp_ic_wi {
        neighbor 10.207.0.58 as 65525;
    };
    protocol bgp Kiel4 from bgp_ic_mz {
        neighbor 10.207.0.58 as 65525;
    };

    protocol bgp Koblenz from bgp_ic_wi {
        neighbor 10.207.0.32 as 65032;
    };
    protocol bgp Koblenz from bgp_ic_mz {
        neighbor 10.207.0.32 as 65032;
    };

    protocol bgp Koeln1 from bgp_ic_wi {
        neighbor 10.207.0.57 as 65528;
    };
    protocol bgp Koeln1 from bgp_ic_mz {
        neighbor 10.207.0.57 as 65528;
    };

    protocol bgp Leipzig1 from bgp_ic_wi {
        neighbor 10.207.0.1 as 65041;
    };
    protocol bgp Leipzig1 from bgp_ic_mz {
        neighbor 10.207.0.1 as 65041;
    };

    protocol bgp Leipzig2 from bgp_ic_wi {
        neighbor 10.207.0.2 as 65041;
    };
    protocol bgp Leipzig2 from bgp_ic_mz {
        neighbor 10.207.0.2 as 65041;
    };

    protocol bgp Ljubljana1 from bgp_ic_wi {
        neighbor 10.207.3.23 as 65023;
    };
    protocol bgp Ljubljana1 from bgp_ic_mz {
        neighbor 10.207.3.23 as 65023;
    };

    protocol bgp Ljubljana2 from bgp_ic_wi {
        neighbor 10.207.3.30 as 64768;
    };
    protocol bgp Ljubljana2 from bgp_ic_mz {
        neighbor 10.207.3.30 as 64768;
    };

    protocol bgp Luebeck1 from bgp_ic_wi {
        neighbor 10.207.0.130 as 65052;
    };
    protocol bgp Luebeck1 from bgp_ic_mz {
        neighbor 10.207.0.130 as 65052;
    };

    protocol bgp Luebeck2 from bgp_ic_wi {
        neighbor 10.207.0.131 as 65052;
    };
    protocol bgp Luebeck2 from bgp_ic_mz {
        neighbor 10.207.0.131 as 65052;
    };

    protocol bgp Oldenburg1 from bgp_ic_wi {
        neighbor 10.207.0.27 as 65513;
    };
    protocol bgp Oldenburg1 from bgp_ic_mz {
        neighbor 10.207.0.27 as 65513;
    };

    protocol bgp Schwarzach1 from bgp_ic_wi {
        neighbor 10.207.0.56 as 65527;
    };
    protocol bgp Schwarzach1 from bgp_ic_mz {
        neighbor 10.207.0.56 as 65527;
    };

    protocol bgp Treuenbrietzen from bgp_ic_wi {
        neighbor 10.207.0.18 as 65045;
    };
    protocol bgp Treuenbrietzen from bgp_ic_mz {
        neighbor 10.207.0.18 as 65045;
    };

    protocol bgp Weimar1 from bgp_ic_wi {
        neighbor 10.207.0.3 as 65042;
    };
    protocol bgp Weimar1 from bgp_ic_mz {
        neighbor 10.207.0.3 as 65042;
    };

    protocol bgp Weimar2 from bgp_ic_wi {
        neighbor 10.207.0.4 as 65042;
    };
    protocol bgp Weimar2 from bgp_ic_mz {
        neighbor 10.207.0.4 as 65042;
    };

    protocol bgp Wermelskirchen1 from bgp_ic_wi {
        neighbor 10.207.0.7 as 65530;
    };
    protocol bgp Wermelskirchen1 from bgp_ic_mz {
        neighbor 10.207.0.7 as 65530;
    };

## bird IPv6:

    # the ff ip of the gateway
    router id 10.112.10.1;  # edit for new     gateway

# routing tables
    table ffhh;

# filter to check ulas
    function is_ula() {
     return (net ~ [ fc00::/7{48,64} ]);
    }
    
    function is_self() {
        return (proto = "static_ffhh");
    }
    
    filter ffhh_internal_export {
            if (proto = "local_ffhh") then accept;
            if (source != RTS_BGP) then reject; 
            if (is_ula() && proto != "static_ffhh") then accept;
            else reject;
    }

# don't use kernel's routes for bird, but export bird's routes to kernel
    protocol kernel {
     scan time 20;  # Scan kernel routing table every 20 seconds
     import none;  # Default is import all
     export all;
    }

# This pseudo-protocol watches all interface up/down events.
    protocol device {
     scan time 10;  # Scan interfaces every 10 seconds
    }

# define our routes
    protocol static static_ffhh {
     table ffhh;
    
        # reject route if announced from external
     route fd51:2bb2:fd0d::/48 reject;
    };
    
    protocol static local_ffhh {
        table ffhh;
        route fd51:2bb2:fd0d::/64 via "br-ffhh";
    };
    
    
    protocol pipe pipe_ffhh {
     peer table ffhh;
     import all;
        export none;
    };
    
# template for internal routing
    template bgp bgp_ibgp {
        table ffhh;
     local as 65112;
     source address fd51:2bb2:fd0d::c01;  # edit: own ip of gateway
        import all;
        export where source = RTS_BGP;
        gateway direct;
        next hop self;
    };
 
# icvpn template for hamburg03
    template bgp bgp_icvpn {
     local as 65112;
     source address fec0::a:cf:0:3d; # edit for new gateway
     table ffhh;
     import where is_ula();
     export where is_self() || (source = RTS_BGP);
    };

# iBGP peerings
    protocol bgp srv01 from bgp_ibgp {
        neighbor fd51:2bb2:fd0d::101 as 65112; # edit: ip of remote gateway
    };
    
    protocol bgp hamburg01 from bgp_ibgp {
     neighbor fd51:2bb2:fd0d::e01 as 65112; # edit: ip of remote gateway
    };
    
    protocol bgp hamburg04 from bgp_ibgp {
     neighbor fd51:2bb2:fd0d::801 as 65112; # edit: ip of remote gateway
    };
    
    protocol bgp hamburg05 from bgp_ibgp {
     neighbor fd51:2bb2:fd0d::d01 as 65112; # edit: ip of remote gateway
    };
    
    protocol bgp hamburg06 from bgp_ibgp {
     neighbor fd51:2bb2:fd0d::f01 as 65112; # edit: ip of remote gateway
    };
    
    protocol bgp hamburg07 from bgp_ibgp {
     neighbor fd51:2bb2:fd0d::a01 as 65112; # edit: ip of remote gateway
    };
    
    protocol bgp hamburg08 from bgp_ibgp {
     neighbor fd51:2bb2:fd0d::b01 as 65112; # edit: ip of remote gateway
    };

# eBGP peerings

    protocol bgp Augsburg1 from bgp_icvpn {
     neighbor fec0::a:cf:0:a as 65050;
    };
    
    protocol bgp Bayreuth from bgp_icvpn {
     neighbor fec0::a:cf:0:19 as 65025;
    };
    
    protocol bgp Berlin1 from bgp_icvpn {
     neighbor fec0::a:cf:0:5 as 44194;
    };
    
    protocol bgp Bielefeld1 from bgp_icvpn {
        neighbor fec0::a:cf:0:59 as 65529;
    };
    
    protocol bgp Bielefeld2 from bgp_icvpn {
        neighbor fec0::a:cf:0:60 as 65529;
    };
    
    protocol bgp diac24 from bgp_icvpn {
        neighbor fec0::a:cf:ac:16 as 64600;
    };
    
    protocol bgp Franken1 from bgp_icvpn {
        neighbor fec0::a:cf:0:17 as 65024;
    };
    
    protocol bgp Franken2 from bgp_icvpn {
        neighbor fec0::a:cf:0:18 as 65024;
    };
    
    protocol bgp Freiburg1 from bgp_icvpn {
        neighbor fec0::a:cf:0:21 as 65060;
    };
    
    protocol bgp Gronau1 from bgp_icvpn {
        neighbor fec0::a:cf:0:50 as 65526;
    };
    
    protocol bgp Gronau2 from bgp_icvpn {
        neighbor fec0::a:cf:0:51 as 65526;
    };
    
    protocol bgp Kiel1 from bgp_icvpn {
     neighbor fec0::a:cf:0:35 as 65525;
    };
    
    protocol bgp Kiel3 from bgp_icvpn {
     neighbor fec0::a:cf:0:36 as 65525;
    };
    
    protocol bgp Kiel4 from bgp_icvpn {
     neighbor fec0::a:cf:0:3a as 65525;
    };
    
    protocol bgp Koeln from bgp_icvpn {
     neighbor fec0::a:cf:0:57 as 65528;
    };
    
    protocol bgp Ljubljana1 from bgp_icvpn {
     neighbor fec0::a:cf:3:23 as 65023;
    };
    
    protocol bgp Ljubljana2 from bgp_icvpn {
     neighbor fec0::a:cf:3:30 as 64768;
    };
    
    protocol bgp Luebeck1 from bgp_icvpn {
     neighbor fec0::a:cf:0:82 as 65052;
    };
    
    protocol bgp Luebeck2 from bgp_icvpn {
     neighbor fec0::a:cf:0:83 as 65052;
    };
    
    protocol bgp Schwarzach from bgp_icvpn {
     neighbor fec0::a:cf:0:56 as 65527;
    };
    
    protocol bgp Weimar1 from bgp_icvpn {
     neighbor fec0::a:cf:0:3 as 65042;
    };
    
    protocol bgp Wermelskirchen1 from bgp_icvpn {
     neighbor fec0::a:cf:0:7 as 65530;
    };

