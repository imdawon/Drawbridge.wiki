# System Design
Drawbridge is a reverse proxy, protected by mTLS by default. 

## Security 
### Remote Attackers
### Compromised Host Machine
While security on a compromised endpoint by definition cannot be guaranteed, we will take steps to prevent unauthorized access and modification of Drawbridge.

- Encrypted SQLite databse contents (not yet implemented)
- 