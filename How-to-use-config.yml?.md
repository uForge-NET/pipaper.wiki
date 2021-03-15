### Example **config.yml** File:
```yaml
settings:
  interactType: right

papers:
  example-paper:
    displayName: "&eExample Paper"
    removeAfterUse: true
    lores:
      - '&bRight click to air with me!'
      - '&euForge!'
    commands:
      - eco give {player} 1000
  healer:
    displayName: "&cHeal!"
    removeAfterUse: false
    lores:
      - '&eHeal yourself!'
    commands:
      - heal {sender}
```

### Parameters
#### Settings
**interactType**: Type of paper interaction. Allowed parameters are: (right, left, both)
#### Papers
**papers**: List of papers. You can add papers from this section.\
**displayName**: In-game display name of paper item. It can be colored.\
**lores**: List of lores. They are paper descriptions. It can be colored.\
**commands**: Command list what will be executed when player interacts with paper.\
**removeAfterUse**: Deletes paper from inventory when it used. (You can give "true" or "false")

### Placeholders
**{sender}** -> Player who interacts with paper.