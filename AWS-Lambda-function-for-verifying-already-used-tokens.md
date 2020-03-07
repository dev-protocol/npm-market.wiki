```js
const { S3 } = require('aws-sdk')
const s3 = new S3()
const headers = {
    'cache-control': [{
        key: 'Cache-Control',
        value: 'max-age=315328464000'
    }]
}
const Bucket = 'devprtcl'


exports.handler = async(event, _, callback) => {
    const { Records } = event
    const [record] = Records
    const { cf } = record
    const { request } = cf
    const { uri } = request
    const params = {
        Bucket,
        Key: `market/npm/npm-access-tokens${uri}`
    }

    const used = await s3.getObject(params).promise().then(() => true).catch(() => false)

    console.log(await s3.putObject({
        ...params,
        ...{
            Body: ''
        }
    }).promise().catch(err => err))

    callback(null, {
        status: used ? 400 : 200,
        headers
    })
}
```