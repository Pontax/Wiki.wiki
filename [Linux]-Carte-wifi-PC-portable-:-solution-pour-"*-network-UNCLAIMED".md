J'ai récemment rencontré un problème avec la carte Wifi de mon laptop (Asus Vivobook S15).
Au démarrage et même après, la carte Wifi n'était plus reconnue sous Debian 11 Bulleye. 

```
$ lshw -C network | grep -B 4 -A 11 'Wireless'
  *-network UNCLAIMED                
       description: Wireless interface
       product: Wireless 8265 / 8275
       vendor: Intel Corporation
```

J'ai pas mal cherché, sans trouvé de solution : le firmware-iwlwifi était bien installé, les pilotes aussi, le module `iwlwifi` du noyau également, ... 

Finalement, je me suis rappelé que j'avais dû booter sur ma partition Windows pour configurer mon module `RFXCom`. 
J'ai alors rebooté sur la partition Windows puis rebooté sur Debian et la carte Wifi avait été libérée et se retrouvait à nouveau fonctionnelle ! 