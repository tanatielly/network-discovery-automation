# Simulação do Mapa de Rede — suíte completa

**Erros: 7** · cenários: 17 · tempo dos cenários: 434.0 s

| Cenário | Erros | Tempo (s) | Coletados | Links | Precisão | Portas | Roteamento | Memória |
|---|---|---|---|---|---|---|---|---|
| 01-semente-unica | 0 | 30.7 | 6/6 | 9/9 | 100% | 100% | 2/2 | 0 conf./0 recol. |
| 02-varredura | 0 | 31.3 | 7/7 | 9/9 | 100% | 100% | 2/2 | 0 conf./0 recol. |
| 03-memoria | 0 | 3.3 | 7/7 | 9/9 | 100% | 100% | 2/2 | 7 conf./0 recol. |
| 04-ssh | 0 | 17.3 | 7/7 | 9/9 | 100% | 100% | 2/2 | 0 conf./0 recol. |
| 05-snmp | 1 | 21.6 | 7/7 | 9/9 | 89% | 89% | 1/1 | 0 conf./0 recol. |
| 06-apis | 1 | 16.7 | 7/7 | 9/9 | 89% | 89% | 2/2 | 0 conf./0 recol. |
| 07-dns | 0 | 30.4 | 7/7 | 9/9 | 100% | 100% | 2/2 | 0 conf./0 recol. |
| 08-credenciais-mistas | 1 | 18.0 | 7/7 | 9/9 | 89% | 89% | 2/2 | 0 conf./0 recol. |
| 09-escopo | 0 | 14.7 | 2/2 | 5/5 | 100% | 100% | 2/2 | 0 conf./0 recol. |
| 10-sequencial | 0 | 54.7 | 7/7 | 9/9 | 100% | 100% | 2/2 | 0 conf./0 recol. |
| 11-snmpv3 | 1 | 8.2 | 3/3 | 4/4 | 75% | 75% | 0/0 | 0 conf./0 recol. |
| 12-carga-conservadora | 1 | 67.4 | 7/7 | 9/9 | 89% | 89% | 2/2 | 0 conf./0 recol. |
| 13-determinismo | 0 | 33.7 | 7/7 | 9/9 | 100% | 100% | 2/2 | 0 conf./0 recol. |
| 14-falha-verificar | 0 | 25.2 | 6/6 | 7/7 | 100% | 100% | 2/2 | 4 conf./2 recol. |
| 15-restaurado | 0 | 11.8 | 7/7 | 9/9 | 100% | 100% | 2/2 | 5 conf./2 recol. |
| 16-api-ui | 2 | None | | | | | | |
| cli | 0 |  | | | | | | |

## Erros

- **05-snmp**: porta errada: dist-frr1:clab-43a90136 <-> srv1:eth1
- **06-apis**: porta errada: dist-frr1:clab-43a90136 <-> srv1:eth1
- **08-credenciais-mistas**: porta errada: dist-frr1:clab-43a90136 <-> srv1:eth1
- **11-snmpv3**: porta errada: dist-frr1:clab-43a90136 <-> srv1:eth1
- **12-carga-conservadora**: porta errada: dist-frr1:clab-43a90136 <-> srv1:eth1
- **16-api-ui**: descoberta pela API: erro: HTTPStatusError: Server error '500 Internal Server Error' for url 'http://127.0.0.1:8765/api/credentials'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500
- **16-api-ui**: verificação pela API não concluiu
