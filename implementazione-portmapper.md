il portmapper contiene una tabella logica di entries, ogni entry ha il formato:
```
program_id,   protocol   , core_id,   port  ,      name
   uint     dgram/seqpkt    int16    uint16   inerface_name
```

in realta\` l'organizzazione effettiva dei dati sara\`:
- std::map<uint program_id, list*[PROTOCOLS_COUNT] protocol>
- PROTOCOLS_COUNT = numero di protocolli supportati (per ora 2)
- protocol[i] = puntatore ad una lista di match che hanno registrato il program_id sul protocollo i
- ogni elemento nella lista di match e` una struttura fatta di ```(core_id, port, name)```

il file portmapper.erpc sara\` qualcosa del tipo:
```
struct pm_entry {
    uint32 program_id
    enum protocol
    int16 core_id
    uint16 port
    string name
}

@static_transport

register(uint32 program_id, enum protocol, int16 core_id, uint16 port, string name) -> bool
unregister(uint32 program_id, enum protocol, int16 core_id, uint16 port, string name) -> bool
lookup_proto(uint32 program_id, enum protocol) -> pm_entry
lookup(uint32 program_id) -> pm_entry
```