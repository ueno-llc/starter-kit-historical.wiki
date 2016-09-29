Install the webpack S3 Plugin:

```bash
npm i -S webpack-s3-plugin
```


Then modify `webpack/release.js` and replace last line with:
```js
// module.exports = [server, client];

client.plugins.push(
  new S3Plugin({
    s3Options: {
      accessKeyId: AWS_ACCESS_KEY_ID,
      secretAccessKey: AWS_SECRET_ACCESS_KEY,
      region: 'us-east-1',
    },
    s3UploadOptions: {
      Bucket: AWS_BUCKET_NAME,
    },
  })
);

webpack(client)
  .run((err, stats) => {
    if (err) throw err;

    const di = server.plugins.findIndex(p => p instanceof webpack.DefinePlugin);

    // Set client hash for server
    if (di >= 0) {
      server.plugins[di].definitions['process.env.CLIENT_HASH'] = JSON.stringify(stats.hash);
    } else {
      server.plugins.push(new webpack.DefinePlugin({
        'process.env.CLIENT_HASH': JSON.stringify(stats.hash),
      }));
    }

    webpack(server)
      .run((serverErr, serverStats) => {
        if (serverErr) throw serverErr;
        console.log(
          serverStats.toString({
            chunks: false,
            colors: true,
          })
        );
      });
  });
```


## Optional: Use built client and styles from S3
Modify server.js and replace:
```html
<script src="/client.js" defer></script>
<link rel="stylesheet" type="text/css" href="/styles.css">
```

With:
```js
const { AWS_BUCKET_NAME, CLIENT_HASH } = process.env;
const bucketUrl = AWS_BUCKET_NAME ? `//${AWS_BUCKET_NAME}.s3.amazonaws.com/` : '/';

...

<script src="${bucketUrl}client.${CLIENT_HASH}.js" defer></script>
<link rel="stylesheet" type="text/css" href="${bucketUrl}styles.css">
```

## Optional: Ignore built assets in heroku slug

Create new file in the project root `.slugignore`:
```
# .slugignore
build/*.jpg
build/*.jpeg
build/*.png
build/*.psd
build/*.pdf
build/*.woff
build/*.ttf
build/*.otf
build/*.mp4
build/*.webm
build/*.ogg
# etc...
```