![URL deduplication · A browser-based JavaScript utility](.github/readme/html.svg)

This small browser tool extracts HTTP and HTTPS addresses with numeric hosts from pasted text. It keeps the first match on each line, removes duplicates and preserves the order in which addresses first appeared.

## Try it locally

Keep [the HTML file](remover-linhas-duplicadas.html) and [its stylesheet](app.css) in the same directory. Open the HTML file in a browser, paste the sample into the first box and use the arrow button.

**Input**

```text
first http://192.0.2.10:8000
again http://192.0.2.10:8000
new https://198.51.100.7/path
plain text
```

**Result**

```text
http://192.0.2.10:8000
https://198.51.100.7
```

## Why the output changes

The built-in regular expression selects the address and optional port. JavaScript’s `Set` removes duplicate matches. The example path drops out because it falls outside the pattern.

The pattern expects IPv4-style text and does not validate addresses or ports. Ordinary duplicate sentences and named domains are outside its scope.

<details>
<summary><strong>Em português</strong></summary>

Abra o HTML, cole o texto no primeiro campo e clique na seta. A ferramenta extrai o primeiro endereço correspondente de cada linha e remove repetições. No exemplo, preserva a porta e descarta o caminho após o endereço.

</details>

---

[João Victor Brandini](https://github.com/Stawyn) · [LinkedIn](https://www.linkedin.com/in/joaovictorbrandini/)
