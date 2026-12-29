# Consistent label explorer

An interactive companion to *The Weight of Three Flags* by Reuven Hodges and
Hanzhang Yin, [arXiv:2612.45309](https://arxiv.org/abs/2612.45309).

**Open the site:** <https://rhodges-math.github.io/consistent-label-explorer/>

The weight formula of the paper writes a type $A$ Schubert structure constant
$c^w_{u,v}$ as a sum of the weights $|\det \mathcal{E}|$ of the consistent labels
$L$ for a strictly Monge basis $\omega$. Enter a triple $(u,v;w)$, choose a basis,
and the site finds every consistent label, shows why each passes the exact
consistency test, and shows why nearby labels fail. All arithmetic is exact, over
$\mathbb{Q}$, and everything runs in the browser.

## Running it locally

This repository is the built site: `index.html` and `assets/`. There is no
build step and no server code. The site must be served over http, because
browsers do not run its background search worker from a `file://` page. From
the repository root, run, for example,

```
python -m http.server 8000
```

and open <http://localhost:8000>.

## License

The site's code is licensed under the [Apache License 2.0](LICENSE). It bundles
KaTeX (MIT License) and the fonts Source Sans 3 and Source Serif 4 (SIL Open
Font License 1.1); see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
