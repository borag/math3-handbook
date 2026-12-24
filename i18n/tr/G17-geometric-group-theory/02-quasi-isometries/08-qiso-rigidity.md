---
title: Katılık
source: content/G17-geometric-group-theory/02-quasi-isometries/08-qiso-rigidity.md
source_hash: "5355d59f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grubun ne kadarını büyük ölçekteki şeklinden bulabiliriz? Bazı gruplar için cevap şudur: sonlu gruplar farkıyla hepsini. Buna kuazi izometrik katılık denir. Bazı sonuçları ispatsız olarak ifade ediyoruz. Tabloda $G$ sonlu üreteçli bir gruptur.

| $G$ şuna kuazi izometriktir | O zaman | Kaynaklar |
| --- | --- | --- |
| $\mathbb{Z}^n$ | $G$'nin $\mathbb{Z}^n$'ye izomorf olan sonlu indeksli bir alt grubu vardır | [@gromov1981b]; [@drutukapovich2018, Bölüm 16] |
| sonlu ranklı bir serbest grup | $G$'nin sonlu indeksli serbest bir alt grubu vardır | [@drutukapovich2018, Bölüm 20]; [@stallings1968]; [@dunwoody1985] |
| $\mathbb{H}^2$ ya da $\pi_1(M_g)$, $g \geq 2$ | $G$, $\mathbb{H}^2$ üzerinde geometrik olarak etki eder | [@tukia1988]; [@gabai1992]; [@cassonjungreis1994] |
| $BS(1, n)$, $n \geq 2$ | $G$'nin öyle bir sonlu normal alt grubu $N$ vardır ki $G/N$ ile $BS(1, n)$ ortak ölçülebilirdir | [@farbmosher1999] |
| $SL(2, \mathbb{Z}[i])$ | $G$'nin öyle bir sonlu normal alt grubu $N$ vardır ki $G/N$ ile $PSL(2, \mathbb{Z}[i])$ ortak ölçülebilirdir | [@schwartz1995] |

Son satır, Schwartz'ın bir teoreminin özel bir durumudur. Bu teorem, rankı bir olan bir simetrik uzay $Y$'nin izometri grubundaki her $\Gamma$ kafesi için, $\Gamma \backslash Y$ kompakt değilse ve $Y$, $\mathbb{H}^2$ değilse geçerlidir. $\mathbb{H}^2$ için yanlıştır: $SL(2, \mathbb{Z})$, rankı sonlu ve en az $2$ olan bütün serbest gruplarla birlikte ikinci satıra aittir.

$m, n \geq 2$ olmak üzere $BS(1, m)$ ve $BS(1, n)$ grupları yalnızca ortak ölçülebilirlerse kuazi izometriktir ve bu, ancak ve ancak $m$ ve $n$ aynı tam sayının kuvvetleri ise geçerlidir [@farbmosher1998]. @fig:qiso-table bu kitaptaki bazı grupları gösteriyor.

::: figure fig:qiso-table {fig=g17-qiso-table width=1.0}
Bu kitaptaki sonlu üreteçli gruplar; burada $K$ Klein şişesidir. Düz bir çizgi ortak ölçülebilir grupları birleştirir. Kesikli çizgi, @prop:qiso-wreath içindeki iki grubu birleştirir; bu gruplar kuazi izometriktir ve ortak ölçülebilir değildir. Farklı kutulardaki gruplar kuazi izometrik değildir.
:::

::: check chk:qiso-rigidity
1. $G$, $\mathbb{Z}$'ye kuazi izometrik olsun. Tablonun hangi satırı uygulanır ve ne verir? $G$, $\mathbb{Z}$'ye izomorf olmak zorunda mıdır?
2. $BS(1, 4)$ ve $BS(1, 8)$ kuazi izometrik midir? $BS(1, 2)$ ve $BS(1, 3)$ kuazi izometrik midir?
:::
