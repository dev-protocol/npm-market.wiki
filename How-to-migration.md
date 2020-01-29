1. Deploy [Dev Protocol](https://github.com/dev-protocol/protocol), then notes PropertyFactory address and MarketFactory address
```bash
protocol$ > npm run deploy <network>
```

2. Edit `.env` in this project
```
MARKET_FACTORY_ADDRESS='<Deployed MarketFactory Contract address>'
PROPERTY_FACTORY_ADDRESS='<Deployed PropertyFactory Contract address>'
```

3. Deploy this project
```bash
npm-market$ > npm run deploy <network>
```
