_If this migration is the first time in the network, it requires to delete `scripts/.log` file._

---

1. Deploy [Dev Protocol](https://github.com/dev-protocol/protocol), then notes MarketFactory and PropertyFactory address
```bash
protocol$ > npm run deploy <network>
```
2. Deploy this project, then notes NpmMarket address
```bash
npm-market$ > npm run deploy <network>
```
3. Send this project to Dev Protocol, then notes a new Market address
```bash
protocol$ > npx truffle console --network <network>
# Truffle console is launch
> MarketFactory.deployed().then(x => x.create('<NpmMarket address>')).then(x => x.logs.find(e => e.event === 'Create').args._market)
```
4. Edit `.env` in this project
```
MARKET_ADDRESS='<Deployed Market Contract address>'
PROPERTY_FACTORY_ADDRESS='<Deployed Property Factory Contract address>'
```
5. Build scripts
```bash
npm-market$ > npm run build
```
6. Execute migrations
```bash
npx truffle exec ./scripts/mvp.js --network <network>
```