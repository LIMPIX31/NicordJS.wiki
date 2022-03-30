```ts
// The event subscription method returns an unsubscribe function, you can call it to unsubscribe from the event
const unsubscribe = client.nion('messageCreate', msg => {
  client.log(LogLevel.INFO, msg.content)
})

client.nionce('messageReactionAdd', reaction => {
  client.log(LogLevel.INFO, 'Reaction Added')
  unsubscribe()
})
```