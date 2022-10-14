```
store = {
  sessionUser: {
    id,
    username,
    firstName,
    lastName,
    email,
    profilePicUrl,
    servers: {
      regularServer: [serverIds],
      dmServerIds: [serverIds]
    }
  },
  regularServer: {
    id : {
      id,
      ownerId,
      name,
      imageUrl,
      isDm,
      channels : [channelIds],
      users: [userIds]
    }
  },
  dmServers: {
    id : {
      id,
      name,
      imageUrl,
      isDm,
      messages: [messageIds]
    }
  },
  channels: {
    id: {
      id,
      serverId,
      name,
      topic,
      isVoice,
      messages: [messageId]
    }
  },
  messages: {
    id: {
      id,
      serverId,
      channelId,
      userId,
      body
    }
  },
  users : {
    id: {
      id,
      username,
      profilePicUrl
    }
  }
}
```