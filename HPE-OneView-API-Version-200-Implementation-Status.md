| Endpoint                                                                     | Verb     | Status               |
| ---------------------------------------------------------------------------- | -------- | :------------------: |
| /rest/enclosures                                                             | GET      | :white_check_mark:   |
| /rest/enclosures                                                             | POST     |  :white_check_mark:  |
|/rest/enclosures/{id}                                                         | DELETE   | :white_check_mark:   |
|/rest/enclosures/{id}                                                         | PATCH    | :white_check_mark:   |
|/rest/enclosures/{id}                                                         | DELETE   |  :white_check_mark:  |
|/rest/enclosures/{id}                                                         | DELETE   |  :white_check_mark:  |
|/rest/enclosures/{id}/configuration                                           | PUT      |  :white_check_mark:  |
|/rest/enclosures/{id}/environmentalConfiguration                              | GET      |   :white_check_mark: |
|/rest/enclosures/{id}/environmentalConfiguration                              | PUT      |  :white_check_mark:  |
|/rest/enclosures/{id}/refreshState                                            | PUT      |:white_check_mark:    |
|/rest/enclosures/{id}/script                                                  | GET      |:white_check_mark:    |
|/rest/enclosures/{id}/sso                                                     | GET      |:white_check_mark:    |
|/rest/enclosures/{id}/utilization                                             | GET      |:white_check_mark:    |
|                                                                              |          |                      |
|/rest/enclosure-groups                                                        | GET      | :white_check_mark:   |
|/rest/enclosure-groups                                                        | POST     | :white_check_mark:   |
|/rest/enclosure-groups/{id}                                                   | GET      | :white_check_mark:   |
|/rest/enclosure-groups/{id}                                                   | PUT      | :white_check_mark:   |
|/rest/enclosure-groups/{id}                                                   | DELETE   | :white_check_mark:   |
|/rest/enclosure-groups/script                                                 | GET      | :white_check_mark:   |
|/rest/enclosure-groups/script                                                 | PUT      | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/ethernet-networks                                                       | GET      | :white_check_mark:   |
|/rest/ethernet-networks                                                       | POST     | :white_check_mark:   |
|/rest/ethernet-networks/bulk                                                  | POST     | :white_check_mark:   |
|/rest/ethernet-networks/{id}                                                  | GET      | :white_check_mark:   |
|/rest/ethernet-networks/{id}                                                  | PUT      | :white_check_mark:   |
|/rest/ethernet-networks/{id}                                                  | DELETE   | :white_check_mark:   |
|/rest/ethernet-networks/{id}/associatedProfiles                               | GET      | :white_check_mark:   |
|/rest/ethernet-networks/{id}/associatedUplinkGroups                           | GET      | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/fc-networks                                                             | GET      | :white_check_mark:   |
|/rest/fc-networks                                                             | POST     | :white_check_mark:   |
|/rest/fc-networks/{id}                                                        | GET      | :white_check_mark:   |
|/rest/fc-networks/{id}                                                        | PUT      | :white_check_mark:   |
|/rest/fc-networks/{id}                                                        | DELETE   | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/fcoe-networks                                                           | GET      | :white_check_mark:   |
|/rest/fcoe-networks                                                           | POST     | :white_check_mark:   |
|/rest/fcoe-networks/{id}                                                      | GET      | :white_check_mark:   |
|/rest/fcoe-networks/{id}                                                      | PUT      | :white_check_mark:   |
|/rest/fcoe-networks/{id}                                                      | DELETE   | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/interconnects                                                           | GET      | :o:                  |
|/rest/interconnects/{id}                                                      | GET      | :o:                  |
|/rest/interconnects/{id}                                                      | PATCH    | :o:                  |
|/rest/interconnects/{id}/ports                                                | PUT      | :o:                  |
|/rest/interconnects/{id}/resetportprotection                                  | PUT      | :o:                  |
|/rest/interconnects/{id}/statistics                                           | PUT      | :white_check_mark:   |
|/rest/interconnects/{id}/statistics/{portName:.+}                             | GET      | :white_check_mark:   |
|/rest/interconnects/{id}/statistics/{portName:.+}/subport/{subportNumber}     | GET      | :white_check_mark:   |
|/rest/interconnects/{id}/update-ports                                         | PUT      | :o:                  |
|/rest/interconnects/{id}/nameServers                                          | GET      | :o:                  |
|                                                                              |          |                      |
|/rest/interconnect-types                                                      | GET      | :o:                  |
|/rest/interconnect-types/{id}                                                 | GET      | :o:                  |
|                                                                              |          |                      |
|/rest/logical-interconnect-groups                                             | GET      | :white_check_mark:   |
|/rest/logical-interconnect-groups                                             | POST     | :white_check_mark:   |
|/rest/logical-interconnect-groups/defaultSettings                             | GET      | :white_check_mark:   |
|/rest/logical-interconnect-groups/{id}                                        | GET      | :white_check_mark:   |
|/rest/logical-interconnect-groups/{id}                                        | PUT      | :white_check_mark:   |
|/rest/logical-interconnect-groups/{id}                                        | DELETE   | :white_check_mark:   |
|/rest/logical-interconnect-groups/{id}/settings                               | GET      | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/switches                                                                | GET      | :o:                  |
|/rest/switches/{id}                                                           | GET      | :o:                  |
|/rest/switches/{id}                                                           | DELETE   | :o:                  |
|/rest/switches/{id}/environmentalConfiguration                                | GET      | :o:                  |
|/rest/switches/{id}/statistics                                                | GET      | :white_check_mark:   |
|/rest/switches/{id}/statistics/{portName:.+}                                  | GET      | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/tasks                                                                   | GET      | :white_check_mark:   |
|/rest/tasks/{id}                                                              | GET      | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/server-hardware/{id}/utilization                                        | GET      | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/power-devices/{id}/utilization                                          | GET      | :white_check_mark:   |
|                                                                              |          |                      |
|/rest/metrics/capability                                                      | GET      | :white_check_mark:   |
|/rest/metrics/configuration                                                   | GET      | :white_check_mark:   |
|/rest/metrics/configuration                                                   | PUT      | :white_check_mark:   |