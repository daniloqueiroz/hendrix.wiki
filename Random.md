# Ideas

* **purple haze** (or just **haze** for short) - userland tool to inspect kernel objects using IPC

# IPC syscalls

* register [protocol] [service_id]: register a server as the handler for a given protocol
  * open question -> do we need multiple services for the same protocol?
* connect [protocol] -> `connect storage`, `connect hendrix`: returns a channel to communicate with the service
* close [channel]
* send [channel] [msg]