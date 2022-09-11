Getting s3s to use nsotokengen to generate f tokens is pretty simple.

Open up `config.txt` and look for `f_gen`. It'll be set to `https://api.imink.app/f` by default, which uses the imink API. Replace that URL with `http://localhost:8080/f`, and you're done.
