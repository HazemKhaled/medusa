# @medusajs/event-bus-postgres

## 2.25.2

### Patch Changes

- [#18392](https://github.com/medusajs/medusa/pull/18392) [`4ec5649`](https://github.com/medusajs/medusa/commit/4ec5649cb30818b38e4d5b0edc9704cb56a1230e) Thanks [@sradevski](https://github.com/sradevski)! - feat(event-bus-postgres): support delay, priority, deduplication and grouped events, as the Redis provider does

- [#18383](https://github.com/medusajs/medusa/pull/18383) [`351590b`](https://github.com/medusajs/medusa/commit/351590bd735c35abdb756cbd0cebb2623de5d074) Thanks [@sradevski](https://github.com/sradevski)! - feat(event-bus-postgres,medusa): add a Postgres event bus provider with at-least-once delivery, retries of only the failed subscribers, dead letters and bounded crash redelivery

- Updated dependencies [[`4b13a9a`](https://github.com/medusajs/medusa/commit/4b13a9a84234a5995aa40be01ff5a32838d98f43)]:
  - @medusajs/framework@2.25.2
