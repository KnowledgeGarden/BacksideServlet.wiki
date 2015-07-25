# A First Look at BacksideServlet REST API and Protocol
**Note**: still in high-rate evolution, subject to change.<br/>

## Token-Based
Core idea is that authentication leads to the return of a **token **created by the server. Client must store this token and return it on subsequent sessions with the server, up until logging out. The server creates a _Ticket_, a kind of credential object which is passed among the processes. That Ticket is cached locally for subsequent sessions, with the token serving as the Ticket's access key.<br/>
## Protocol
The protocol entails a REST URL which includes:
1. application specifier, e.g. "admin/"
2. a JSON string which includes:
   * Verb
   * UserIdentity (on most POST operations)
   * Cargo (on most POST operations).


