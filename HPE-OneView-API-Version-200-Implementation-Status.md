| Endpoint                                                                                | Verb     | Status               |
| --------------------------------------------------------------------------------------- | -------- | :------------------: |
|<sub>**Enclosure**</sub>                                                                                                   |
|<sub>/rest/enclosures</sub>                                                              | GET      | :white_check_mark:   |
|<sub>/rest/enclosures</sub>                                                              | POST     | :white_check_mark:   |
|<sub>/rest/enclosures/{id}</sub>                                                         | DELETE   | :white_check_mark:   |
|<sub>/rest/enclosures/{id}</sub>                                                         | PATCH    | :white_check_mark:   |
|<sub>/rest/enclosures/{id}</sub>                                                         | DELETE   | :white_check_mark:   |
|<sub>/rest/enclosures/{id}</sub>                                                         | DELETE   | :white_check_mark:   |
|<sub>/rest/enclosures/{id}/configuration</sub>                                           | PUT      | :white_check_mark:   |
|<sub>/rest/enclosures/{id}/environmentalConfiguration</sub>                              | GET      | :white_check_mark:   |
|<sub>/rest/enclosures/{id}/environmentalConfiguration</sub>                              | PUT      | :white_check_mark:   |
|<sub>/rest/enclosures/{id}/refreshState</sub>                                            | PUT      | :white_check_mark:   |
|<sub>/rest/enclosures/{id}/script</sub>                                                  | GET      | :white_check_mark:   |
|<sub>/rest/enclosures/{id}/sso</sub>                                                     | GET      | :white_check_mark:   |
|<sub>/rest/enclosures/{id}/utilization</sub>                                             | GET      | :white_check_mark:   |
|<sub>**Enclosure Group**</sub>                                                                                             |
|<sub>/rest/enclosure-groups</sub>                                                        | GET      | :white_check_mark:   |
|<sub>/rest/enclosure-groups</sub>                                                        | POST     | :white_check_mark:   |
|<sub>/rest/enclosure-groups/{id}</sub>                                                   | GET      | :white_check_mark:   |
|<sub>/rest/enclosure-groups/{id}</sub>                                                   | PUT      | :white_check_mark:   |
|<sub>/rest/enclosure-groups/{id}</sub>                                                   | DELETE   | :white_check_mark:   |
|<sub>/rest/enclosure-groups/script</sub>                                                 | GET      | :white_check_mark:   |
|<sub>/rest/enclosure-groups/script</sub>                                                 | PUT      | :white_check_mark:   |
|<sub>**Ethernet Network**</sub>                                                                                            |
|<sub>/rest/ethernet-networks</sub>                                                       | GET      | :white_check_mark:   |
|<sub>/rest/ethernet-networks</sub>                                                       | POST     | :white_check_mark:   |
|<sub>/rest/ethernet-networks/bulk</sub>                                                  | POST     | :white_check_mark:   |
|<sub>/rest/ethernet-networks/{id}</sub>                                                  | GET      | :white_check_mark:   |
|<sub>/rest/ethernet-networks/{id}</sub>                                                  | PUT      | :white_check_mark:   |
|<sub>/rest/ethernet-networks/{id}</sub>                                                  | DELETE   | :white_check_mark:   |
|<sub>/rest/ethernet-networks/{id}/associatedProfiles</sub>                               | GET      | :white_check_mark:   |
|<sub>/rest/ethernet-networks/{id}/associatedUplinkGroups</sub>                           | GET      | :white_check_mark:   |
|<sub>**FC Network**</sub>                                                                                                  |
|<sub>/rest/fc-networks</sub>                                                             | GET      | :white_check_mark:   |
|<sub>/rest/fc-networks</sub>                                                             | POST     | :white_check_mark:   |
|<sub>/rest/fc-networks/{id}</sub>                                                        | GET      | :white_check_mark:   |
|<sub>/rest/fc-networks/{id}</sub>                                                        | PUT      | :white_check_mark:   |
|<sub>/rest/fc-networks/{id}</sub>                                                        | DELETE   | :white_check_mark:   |
|<sub>**FCoE Network**</sub>                                                                                                |
|<sub>/rest/fcoe-networks</sub>                                                           | GET      | :white_check_mark:   |
|<sub>/rest/fcoe-networks</sub>                                                           | POST     | :white_check_mark:   |
|<sub>/rest/fcoe-networks/{id}</sub>                                                      | GET      | :white_check_mark:   |
|<sub>/rest/fcoe-networks/{id}</sub>                                                      | PUT      | :white_check_mark:   |
|<sub>/rest/fcoe-networks/{id}</sub>                                                      | DELETE   | :white_check_mark:   |
|<sub>**Interconnects**</sub>                                                                                               |
|<sub>/rest/interconnects</sub>                                                           | GET      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}</sub>                                                      | GET      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}</sub>                                                      | PATCH    | :white_check_mark:   |
|<sub>/rest/interconnects/{id}/ports</sub>                                                | PUT      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}/resetportprotection</sub>                                  | PUT      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}/statistics</sub>                                           | PUT      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}/statistics/{portName:.+}</sub>                             | GET      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}/statistics/{portName:.+}/subport/{subportNum}</sub>        | GET      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}/update-ports</sub>                                         | PUT      | :white_check_mark:   |
|<sub>/rest/interconnects/{id}/nameServers</sub>                                          | GET      | :white_check_mark:   |
|<sub>**Interconnect Type**</sub>                                                                                           |
|<sub>/rest/interconnect-types</sub>                                                      | GET      | :white_check_mark:   |
|<sub>/rest/interconnect-types/{id}</sub>                                                 | GET      | :white_check_mark:   |
|<sub>**Logical Interconnect Group**</sub>                                                                                  |
|<sub>/rest/logical-interconnect-groups</sub>                                             | GET      | :white_check_mark:   |
|<sub>/rest/logical-interconnect-groups</sub>                                             | POST     | :white_check_mark:   |
|<sub>/rest/logical-interconnect-groups/defaultSettings</sub>                             | GET      | :white_check_mark:   |
|<sub>/rest/logical-interconnect-groups/{id}</sub>                                        | GET      | :white_check_mark:   |
|<sub>/rest/logical-interconnect-groups/{id}</sub>                                        | PUT      | :white_check_mark:   |
|<sub>/rest/logical-interconnect-groups/{id}</sub>                                        | DELETE   | :white_check_mark:   |
|<sub>/rest/logical-interconnect-groups/{id}/settings</sub>                               | GET      | :white_check_mark:   |
|<sub>**Switch**</sub>                                                                                                      |
|<sub>/rest/switches</sub>                                                                | GET      | :white_check_mark:   |
|<sub>/rest/switches/{id}</sub>                                                           | GET      | :white_check_mark:   |
|<sub>/rest/switches/{id}</sub>                                                           | DELETE   | :white_check_mark:   |
|<sub>/rest/switches/{id}/environmentalConfiguration</sub>                                | GET      | :white_check_mark:   |
|<sub>/rest/switches/{id}/statistics</sub>                                                | GET      | :white_check_mark:   |
|<sub>/rest/switches/{id}/statistics/{portName:.+}</sub>                                  | GET      | :white_check_mark:   |
|<sub>**Server Profile Template**</sub>                                                                                     |
|<sub>/rest/server-profile-templates</sub>                                                |GET       |:white_check_mark:    |
|<sub>/rest/server-profile-templates</sub>                                                |POST      |:white_check_mark:    |
|<sub>/rest/server-profile-templates/{id}</sub>                                           |GET       |:white_check_mark:    |
|<sub>/rest/server-profile-templates/{id}</sub>                                           |PUT       |:white_check_mark:    |
|<sub>/rest/server-profile-templates/{id}</sub>                                           |DELETE    |:white_check_mark:    |
|<sub>/rest/server-profile-templates/{id}/new-profile</sub>                               |GET       |:white_check_mark:    |
|<sub>**Server Profile**</sub>                                                                                              |
|<sub>/rest/server-profiles</sub>                                                         |GET       | :white_check_mark:   |
|<sub>/rest/server-profiles</sub>                                                         |POST      | :white_check_mark:   |
|<sub>/rest/server-profiles</sub>                                                         |DELETE    |:o:                   |
|<sub>/rest/server-profiles/available-networks</sub>                                      |GET       |:o:                   |
|<sub>/rest/server-profiles/available-servers</sub>                                       |GET       |:o:                   |
|<sub>/rest/server-profiles/available-storage-systems</sub>                               |GET       |:o:                   |
|<sub>/rest/server-profiles/available-targets</sub>                                       |GET       |:o:                   |
|<sub>/rest/server-profiles/profile-ports</sub>                                           |GET       |:o:                   |
|<sub>/rest/server-profiles/{id}</sub>                                                    |GET       | :white_check_mark:   |
|<sub>/rest/server-profiles/{id}</sub>                                                    |PUT       | :white_check_mark:   |
|<sub>/rest/server-profiles/{id}</sub>                                                    |DELETE    | :white_check_mark:   |
|<sub>/rest/server-profiles/{id}</sub>                                                    |PATCH     |:o:                   |
|<sub>/rest/server-profiles/{id}/compliance-preview</sub>                                 |GET       |:o:                   |
|<sub>/rest/server-profiles/{id}/messages</sub>                                           |GET       |:o:                   |
|<sub>/rest/server-profiles/{id}/transformation</sub>                                     |GET       |:o:                   |
|<sub>**Connection Template**</sub>                                                                                         |
|<sub>/rest/connection-templates</sub>                                                    |GET       | :white_check_mark:   |
|<sub>/rest/connection-templates/defaultConnectionTemplate</sub>                          |GET       | :white_check_mark:   |
|<sub>/rest/connection-templates/{id}</sub>                                               |GET       | :white_check_mark:   |
|<sub>/rest/connection-templates/{id}</sub>                                               |PUT       | :white_check_mark:   |
|<sub>**Fabric**</sub>                                                                                                      |
|<sub>/rest/fabrics</sub>                                                                 |GET       | :white_check_mark:   |
|<sub>/rest/fabrics/{id}</sub>                                                            |GET       | :white_check_mark:   |
|<sub>**Logical Downlink**</sub>                                                                                            |
|<sub>/rest/logical-downlinks</sub>                                                       |GET       | :white_check_mark:   |
|<sub>/rest/logical-downlinks/withoutEthernet</sub>                                       |GET       | :white_check_mark:   |
|<sub>/rest/logical-downlinks/{id}</sub>                                                  |GET       | :white_check_mark:   |
|<sub>/rest/logical-downlinks/{id}/withoutEthernet</sub>                                  |GET       | :white_check_mark:   |
|<sub>**Task**</sub>                                                                                                        |
|<sub>/rest/tasks</sub>                                                                   | GET      | :white_check_mark:   |
|<sub>/rest/tasks/{id}</sub>                                                              | GET      | :white_check_mark:   |
|<sub>**Server Hardware**</sub>                                                                                             |
|<sub>/rest/server-hardware/{id}/utilization</sub>                                        | GET      | :white_check_mark:   |
|<sub>**Power Device**</sub>                                                                                                |
|<sub>/rest/power-devices/{id}/utilization</sub>                                          | GET      | :white_check_mark:   |
|<sub>**Metric Streaming**</sub>                                                                                            |
|<sub>/rest/metrics/capability</sub>                                                      | GET      | :white_check_mark:   |
|<sub>/rest/metrics/configuration</sub>                                                   | GET      | :white_check_mark:   |
|<sub>/rest/metrics/configuration</sub>                                                   | PUT      | :white_check_mark:   |