# **TUTORIAL 01**
# 1. [Primer Programa](#Topic-title-0)

## _by Darwin Gomez_






# EVENTOS
Eventos. Los eventos son un tipo de dato que sirve para emitir avisos de que ocurrió alguna acción en particular.
Puede ser utilizado por clientes para escuchar cambios importantes, y también pueden utilizarse para indexar información.
Protocolos como [TheGraph](https://thegraph.com/en/) utilizan indexación de eventos para agregación de información
Atencion que los eventos consumen gas por esto debemos tener mucho cuidado

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Eventos {
    
    uint[] public numeros;
    string public resultado;
    
    event NotificacionDeCondicion(bool condicion);
    
    constructor(bool condicion) {
        if (condicion) {
            resultado = "Condicion True";
        }
        else {
            resultado = "Condicion False";
        }
        
        emit NotificacionDeCondicion(condicion);
        
        for (uint iterador = 0; iterador < 10; iterador++) {
            numeros.push(iterador);
        }
    }
    
}
```

# FUNCIONES

FUNCIONES Funciones
Son piezas de código definidas por un nombre, parámetros y modificadores.
Y que pueden ser invocadas desde otras partes de un contrato.
o fuera del mismo para realizar una accion.
El ingreso de parametros es opcional asi como el retorno del valor, puede que una funcion no retorne valores y solo ejecute una accion.


```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Funciones {
    
    function Suma(uint numero1, uint numero2) public pure returns (uint) {
        return sumaInterna(numero1,numero2);
    }
    
    function sumaInterna(uint numero1, uint numero2) private pure returns(uint) {
        return numero1 + numero2;
    }
    
    uint private resultado;
    
    function ObtenerResultado() public view returns (uint) {
        return resultado;
    }
    
}
```

MODIFICADORES
Modificadores
Los modificadores son funciones especiales por el usuario y que se añaden a otra función para envolver su funcionamiento.
Ejecutan codigo al inicio de la funcion, su uso esta ligado a la restriccion de permisos, para la llamada de las mismas.

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Modificadores {
    
    address private owner;
    string private nombreOwner;
    
    constructor(string memory nombre) {
        owner = msg.sender;
        nombreOwner = nombre;
    }
    
    function Suma(uint numero1, uint numero2) public view EsOwner() returns (uint) {
        return numero1 + numero2;
    }
    
    modifier EsOwner() {
        if (msg.sender != owner) revert();
        _;
    }
    
}
```

XXXXX


```

```


XXXXXX



```

```

XXXXX

```

```

