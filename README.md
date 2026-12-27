# Perlog
Lets research about methods to log a udp network 

## Description
Temos ComponenteA e Componente B

``` mermaid 
sequenceDiagram
    participant UDPnetwork
    participant ProjetoA
    participant ProjetoB
    participant HD
    UDPnetwork->>ProjetoA: "Messages"
    ProjetoA->>ProjetoB: "Data"
    ProjetoB->>HD: "Filestream"    
```
