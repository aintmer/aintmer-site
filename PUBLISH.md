# Publish aintmer.com

Create one public GitHub repository named `aintmer-site` under the `aintmer` account. From this folder, publish the reviewed `web2` commit as its `main` branch:

```sh
git remote add origin git@github.com:aintmer/aintmer-site.git
git push -u origin web2:main
```

In **Repository → Settings → Pages**, choose **GitHub Actions** as the source. Let the included Pages workflow finish, set the custom domain to `aintmer.com`, and enable **Enforce HTTPS** once GitHub makes it available. Do not change the existing `aintmer.github.io/cytosphere/` project.

At Scaleway DNS, add these records (use the zone’s normal TTL):

```text
@    A      185.199.108.153
@    A      185.199.109.153
@    A      185.199.110.153
@    A      185.199.111.153
@    AAAA   2606:50c0:8000::153
@    AAAA   2606:50c0:8001::153
@    AAAA   2606:50c0:8002::153
@    AAAA   2606:50c0:8003::153
www  CNAME  aintmer.github.io.
```

GitHub’s current source for those values and the apex/`www` redirect behavior: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
