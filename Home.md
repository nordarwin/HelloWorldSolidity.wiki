# **TUTORIAL 01**
# Curso de Introducción a Solidity
# 1. [Primer Programa](#Topic-title-0)
## _by Darwin Gomez_
Conviértete en blockchain developer una línea de código a la vez y despliega contratos inteligentes a través de Solidity, el lenguaje de programación mas importante en web3.

Aprende la sintaxis y estructura del lenguaje
Realiza y recibe transferencias de $ETHER desde un contrato
Maneja los costos de gas en tus despliegues de código

# LA IMPORTANCIA DE LA WEB3 Y DE SOLIDITY
Más importante incluso que Solidity es la EVM (Ethereum Virtual Machine), por su impacto cultural y tecnológico al implementarse en distintos blockchains.
Solidity es un lenguaje que compila hacia la EVM, por lo que es compatible con redes como BSC, Polygon, RSK, TRON, etc.
https://ethereum.org/en/developers/docs/evm/

# WEB3
Aplicaciones que funcionan sobre internet, integrando tecnologias como big data e inteligencia artificial para lograr escenarios como las redes sociales.

# BLOCKCHAIN
La aparicion de esta tecnologia juega un rol clave en la evolucion de la web3 ya que agrega una caracteristica innovadora: la descentralizacion.

# SOLIDITY
No existe una sola plataforma blockchain, pero en la diversidad se destacan aquellas, que agregan la capacidad de ejecutar codigo. Solidity es un lenguaje especialmente creado para el diseño de este codigo conocido como contratos inteligentes.

#INTRODUCCION A LA PROGRAMACION CON SOLIDITY
# ESTRUCTURA DE UN CONTRATO




# XXXXX

```

```


# XXXXX

```

```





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

# MODIFICADORES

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

# MANEJO DE ERRORES
***
assert:
Permite evaluar un valor. Se utiliza para pruebas, compara dos valores
***
revert:
Interrumpe la ejecucion de una funcion. Y revierte todos los cambios realizados hasta el momento. Es un error que regresa todas las modificaciones de estado realizadas durante la ejecución de la función. Recibe por parámetro un mensaje de error
***
require:
Evalua una condicion y en caso de no cumplirla, ejecuta un revert. Es una variación del revert que recibe por parámetro una expresión booleana y revierte si esta expresión es falsa.
Cabe destacar que cualquier consumo de gas ejecutado hasta el momento de un revert se debe pagar, porque el cómputo fué utilizado

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Errores {
    
    address private owner;
    
    constructor() {
        owner = msg.sender;
    }
    
    function Suma(uint numero1, uint numero2) public view EsOwner() returns (uint) {
        return numero1 + numero2;
    }
    
    modifier EsOwner() {
        require(msg.sender == owner, "El usuario no es el creador del contrato");
        _;
    }
    
}
```

# TIPOS DE ALMACENAMIENTO
Tipos de almacenamiento
***
Storage: Memoria persistente. Es el más costoso. Similar a la memoria ROM
***
Memory: Variables temporales durante ejecución. Se asimila a la RAM
***
Calldata: Es donde se alojan los parametros y su comportamiento es similar al de memory Son constantes definidas en el entorno de ejecución de una variable. No son modificables.
***
### Memoria dinámica
La razón por la que un string necesita un sufijo que indique el uso de memoria, es debido a que es memoria dinámica, por lo que calldata no puede alocar una cantidad definida de memoria, por lo que tenemos que indicarle que esa variable la pase por la memoria volátil (RAM/memory), para que la función la pueda manejar correctamente.
Este efecto ocurre con cualquier cosa que sea de tamaño no definido, por ejemplo:
Un arreglo
Un string

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Almacenamiento {
    
    string private nombre;
    
    constructor(string memory palabra) {
        nombre = palabra;
    }
    
}
```

# GAS Y COMISIONES
Gas y comisiones
El gas nos indica cuanto procesamiento es necesario para ejecutar una accion. Es el poder de computo, la unidad es fija.
El gas es una unidad de medida para el procesamiento de la EVM. Se mide en unidades de gas, y es constante para las mismas operaciones.
***
gasPrice: Es la cantidad de ETH que pagamos por unidad de gas. Es decir, aunque el gas sea constante, la demanda por ese gas puede subir el precio.
***
gasCost: Es la cantidad de unidades de gas que generó la ejecución
***
gasFee:
Es la comision que se le paga al minero por validar nuestra transaccion. Cuando implementamos un contrato o escribimos un valor tambien estamos realizando una transaccion. 
Gas cost * Gas Price
***
Gas TOTAL
Es la cantidad total que se debe pagar por la operacion que realizamos.

`Gas Total = ( Gas * Gas Price) + Gas Fee`

***
Priority fee
A partir del [EIP1559 ](https://eips.ethereum.org/EIPS/eip-1559), se realizaron cambios importantes al mercado de gas, y se contempla el priority fee, que es el extra que menciona Sebastián, y es una propina para el minero con la cuál se obtiene prioridad en la ejecución

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Gas {
    
    uint public numero;
    
    function asignarNumero(uint entrada) public {
        numero = entrada;
    }

}
```

# TRANSFERENCIA DE ETHER DESDE UN CONTRATO
Transferencia de ether desde un contrato
send: Envía un monto de ether a una dirección y retorna false si la transferencia no se realiza
transfer: Envía un monto de ether a una direccion e interrumpe la ejecuion de la funcion y revierte si no se puede realizar la accion.
call: Esta es más complicada, pero básicamente realiza una llamada hacia una dirección. Incluso se pueden llamar funciones de otro contrato si se le pasa un address válido y la llamada dentro del parámetro data. No obstante, al ser un mensaje, puede llevar ether, y por eso se usa para envíos. Retorna el resultado de la función llamada (si es que fué el caso)

### DIFERENCIAS
SEND Y TRANSFER requieren que las transacciones sean de tipo payable, CALL no lo requiere.
SEND Y TRANSFER tienen un limite de gas fijo de 2300 de gas, CALL no tiene limite de gas por defecto, pero se puede configurar.
CALL permite llamara funciones si la direccion especificada es un contrato


```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Transferencia {
    
    constructor() payable {
        
    }
    
    function transferenciaPorSend(address destino, uint monto) public returns(bool) {
        bool salida = payable(destino).send(monto);
        return salida;
    }
    
    function transferenciaPorTransfer(address destino, uint monto) public {
        payable(destino).transfer(monto);
    }
    
    function transferenciaPorCall(address destino, uint monto) public returns (bool) {
        (bool salida, bytes memory respuesta) = destino.call{value:monto, gas: 1000}("");
        return salida;
    }
}
```

# FORMAS DE RECIBIR ETHER DESDE UN CONTRATO
Recibir Ether desde un contrato
***
Receive: Recibe el saldo de trasferencias sin parámetros.
***
FallBack: Recibe información adjunta a la trasferencia por medio de los parámetros.
***
Función Payable: Se especifica el tipo payable a una función que puede recibir trasferencias.
***
### FORMAS DE RECIBIR ETHER DESDE UN CONTRATO
Cuando se envia una transferencia lo primero que se intenta es verificar si existe una funcion con la firma especificada, si no se encuentra se buscara una funcion fallback que reciba parametros.
https://www.educative.io/answers/how-to-receive-ethers-inside-a-smart-contract

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

contract Recepcion {
    
    mapping(address => uint) balances;
    uint public saldoEnviado;
    
    receive() external payable {
        balances[msg.sender] += msg.value;
    }
    
    fallback() external payable {
        
    }
    
    function recibirSaldo(uint numero) public payable {
        saldoEnviado = msg.value;
        
        uint monto = numero;
    }
    
}
```

# IMPORTAR UNA DEPENDENCIA
Con la sentencia import podemos hacer referencia a un contrato que este definido en el mismo ambito en el que estamos trabajando. Tambien podemos importar contratos, que se encuentren en un repositorio o en npm.
Ademas de contratos podemos importar librerias que son similares a los contratos, pero no tienen estado y solo brindan utilidad.
### Open Zeppelin Contracts
### https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/math/SafeMath.sol

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

import "@openzeppelin/contracts/utils/math/SafeMath.sol";

contract Importacion {
    
    function sumarNumeros(uint numero1, uint numero2) public pure returns (uint) {
        return SafeMath.add(numero1,numero2);
    }
    
}
```


# HERENCIA
La herencia es la oportunidad que tenemos de reutilizar codigo que esta en un contrato y pasarlo a otro codigo ya validado. A la herencia la identificamos con sentencia is
Si un contrato tiene un constructor con parametros, debemos indicar que valores debe tomar ese constructor para poder derivarse.
Solidity esta orientado a contratos. La unidad central es el contrato.

### OVERRIDE
Podemos definir funciones de tipo virtual, para indicar que pueden ser redefinidas en sus contratos derivados.
Cuando se redefine una funcion se debe indicar el tipo "override" en su declaracion.
Solidity is an object-oriented, high-level language for implementing smart contracts. Smart contracts are programs which govern the behaviour of accounts within the Ethereum state.
Si una funcion virtual no define implementacion, el contrato se convierte en un contrato abstracto.

### INTERFACES
Nos permite definir el comportamiento que queremos que tenga un contrato.
Se implementa igual que la herencia de contratos.
Sus funciones no tienen implementacion, solo encabezados.

### SUPER
Podemos hacer referencia a algun elemento o funcion de la clase superior por medio de la sentencia "super"
Con "super" vamos a poder llamar a funciones de la forma en que esten escritas en el contrato anterior, simplemente con la sentencia super.

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

import "./Interface.sol";
import "./Modificadores.sol";

contract Herencia is Suma, Modificadores {
    
    constructor(string memory nombreNuevo) Modificadores(nombreNuevo) {
        
    }
    
    function sumar(uint numero1, uint numero2) public override EsOwner() view returns(uint) {
        return numero1 + numero2;
    }
    
}
```
### INTERFASES

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

interface Suma {
    
    function sumar(uint numero1, uint numero2) external returns (uint);
    
}
```


# POLIMORFISMO
###INSTANCIAR UN CONTRATO EN OTRO CONTRATO
Dentro de un contrato podemos hacer referencia a otro contrato ya implementado en la red a traves de su direccion. Para esto podemos utilizar el tipo de contrato al que referenciamos o bien alguna de sus clases superiores.

### POLIMORFISMO
Capacidad de poder utilizar contratos derivados en estructuras superiores.

```
// SPDX-License-Identifier: GPL-3.0

pragma solidity >=0.7.0 <0.9.0;

import "./Interface.sol";

contract Polimorfismo {
    
    function sumarDesdeContrato(uint numero1, uint numero2, address direccionContrato)
        public returns(uint) {  
            Suma interfaceSuma = Suma(direccionContrato);
            return interfaceSuma.sumar(numero1,numero2);
    } 
    
}
```


# XXXXX

```

```







