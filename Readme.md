# Comandos Switch Cisco

Tal vez ayude, solo talvez...

Los "{}" son parametros, donde deberas poner un valor, mientras que los "()" son valores de ejemplo.

## Índice

- [Subneteo](#subneteo)
    - [Cantidad de subredes](#cantidad-de-subredes)
    - [Cantidad de hosts por subred](#cantidad-de-hosts-por-subred)
- [Para configurar desde cero el switch](#para-configurar-desde-cero-el-switch)
- [Configurar la IP del switch](#configurar-la-ip-del-switch)
- [Configurar VLANs](#configurar-vlans)
    - [Ver VLANs creadas](#ver-vlans-creadas)
    - [Ejemplo del documento](#si-es-que-es-el-mismo-pdf-que-vi-las-subredes-son-estas)

---

## Subneteo
#### Cantidad de subredes
 - $2^n = hosts $

#### Cantidad de hosts por subred
 - $2^n - 2 >= hosts$


## Para configurar desde cero el switch

#### Luego de "formatear" el switch, sigue lo siguiente

- Configurar el acceso "admin" para restringir el acceso a la configuracion del switch 

    ``` cmd
    switch> enable
    switch# conf term
    switch(config)# hostname {tu_nombre}
    bmaster(config)# enable secret {contraseña} 
    ```
- Para restringir el acceso fisico al switch (conexion por cable), realiza lo siguiente:

    ``` cmd
    bmaster(config)# line console 0
    bmaster(config)# password {contraseña_switch}
    bmaster(config)# login
    bmaster(config)# exit
    ```
- Puedes crear un **usuario** para conectarte al switch mediante **SSH**
  
    ``` cmd
    bmaster(config)# username {nombre_usuario} secret {contraseña_usuario} 
    ```

    * Para continuar, configuremos el acceso remoto

     ``` cmd
    bmaster(config)# ip domain-name {nombre_dominio (ejem: red.local)}
    bmaster(config)# crypto key generate rsa
    bmaster(config)# line vty 0 4
    bmaster(config)# login local
    bmaster(config)# transport input ssh
    bmaster(config)# exit
    ```
- Encriptar las contraseñas:

    ``` cmd
    bmaster(config)# service password-encryption
    ```


- Finalmente, **GUARDAMOS TODO**:
    ``` cmd
    bmaster(config)# end
    bmaster# write memory
    ```

## Configurar la ip del switch

#### Accedemos al switch y seguimos los siguientes pasos:
- La IP del switch se encuentra en la interfaz visual (SVI)

    ``` cmd
    bmaster(config)# interface vlan 1
    bmaster(config-if)# ip address {ip_switch} 255.255.255.0 
    bmaster(config-if)# no shutdown
    bmaster(config-if)# exit
    ```
- Configurar Gateway

    ``` cmd
    bmaster(config)# ip default-gateway {ip_gateway (192.168.1.1)}
    ```

- Guardamos todo con `write memory`.


## Configurar VLAN's

### Accedemos al switch (_terminal mode_) y seguimos los siguientes pasos:

#### Esto es por cada VLAN


- Creacion de la VLAN:

    ``` cmd
    bmaster(config)# vlan {numero_vlan}
    bmaster(config-vlan)# name {nombre_vlan} 
    bmaster(config-vlan)# exit
    ```

- Establecer rangos de puertos:

    ``` cmd
    bmaster(config)# interface range fa0/{rango (1-5)}
    bmaster(config-if-range)# switchport mode access 
    bmaster(config-if-range)# switchport access vlan {numero_vlan}
    ```
- Establecer subred en la vlan:

    ``` cmd
    bmaster(config)# interface vlan {numero_vlan}
    bmaster(config-if)# ip address {ip_vlan} {mascara_vlan}
    bmaster(config-if)# no shutdown
    bmaster(config-if)# exit
    ```

#### Ver VLAN's creadas

``` cmd
bmaster# show vlan brief
```


#### Ver puertos y vlan

``` cmd
bmaster# show running-config
```

#### Hacer "ping" a una VLAN desde la terminal

``` cmd
bmaster# ping {ip_vlan}
```

##### Si es que es el mismo pdf que vi, las subredes son estas:

<table>
        <thead>
            <tr>
                <th>VLAN</th>
                <th>Red (ID)</th>
                <th>Rango de IPs Usables</th>
                <th>Broadcast</th>
                <th>Máscara</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><span class="badge">VLAN 10</span></td>
                <td><code>172.16.zz.0</code></td>
                <td><code>172.16.zz.1</code> - <code>172.16.zz.14</code></td>
                <td><code>172.16.zz.15</code></td>
                <td>/28</td>
            </tr>
            <tr>
                <td><span class="badge">VLAN 20</span></td>
                <td><code>172.16.zz.16</code></td>
                <td><code>172.16.zz.17</code> - <code>172.16.zz.30</code></td>
                <td><code>172.16.zz.31</code></td>
                <td>/28</td>
            </tr>
            <tr>
                <td><span class="badge">VLAN 30</span></td>
                <td><code>172.16.zz.32</code></td>
                <td><code>172.16.zz.33</code> - <code>172.16.zz.46</code></td>
                <td><code>172.16.zz.47</code></td>
                <td>/28</td>
            </tr>
        </tbody>
    </table>
