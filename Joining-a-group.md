### JoinGroup overview

A member of a consumer group has to send its member id with consumer group-related requests. When a new consumer joins a group, it needs to get assigned a member id by the server. The way this is done is through a JoinGroup request: a new member sends a JoinGroup request with an empty member id field, and receives a JoinGroup response from the broker that contains a freshly generated member id.

Kafka recently made a change to the way brokers respond to JoinGroup requests.<sup>1</sup> Apparently, before this change it was sufficient for a consumer to send a single JoinGroup request with an empty member id in order to join the group. Now, new consumers have to send _two_ JoinGroup requests to actually join. The first is to get the new member id from the server, and the second is to confirm that the consumer is using that id. The response to the first request has its error_code field set to 79 (MEMBER_ID_REQUIRED). Though this is an error code, it does not mean that the client is misbehaving; rather, it is an expected part of joining a group as of this change to the protocol.

If, instead of sending a second JoinGroup request, the consumer attempts to continue by sending a SyncGroup request, the SyncGroup response will be empty, with its error_code field set to 25 (UNKNOWN_MEMBER_ID).

Once the second JoinGroup response has been received, the consumer can send a SyncGroup request, receive its assigned partitions from the group leader, and begin consuming.

### Why does the JoinGroup request even have a member id field?

JoinGroup requests are also sent in response to a consumer rebalance. That is, when a consumer joins a group that has already begun consuming records, all other consumers are required to rejoin the group by sending new JoinGroup and SyncGroup requests. When rejoining, a consumer must send its actual member id. Requiring all group members to join and sync at once ensures that no two members ever consume on the same partitions.

Failing to rejoin within a period of time specified by the group leader results in the member being dropped from the group. Being dropped from the group is indicated by the server responding with error code 25 (UNKNOWN_MEMBER_ID).

### Sources
1. https://cwiki.apache.org/confluence/display/KAFKA/KIP-394%3A+Require+member.id+for+initial+join+group+request
2. JoinGroup request and response https://kafka.apache.org/protocol#The_Messages_JoinGroup
3. SyncGroup request and response https://kafka.apache.org/protocol#The_Messages_SyncGroup
4. List of error codes https://kafka.apache.org/protocol#protocol_error_codes