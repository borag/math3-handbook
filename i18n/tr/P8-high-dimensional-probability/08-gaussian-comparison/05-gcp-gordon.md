---
title: Gordon eşitsizliği
source: content/P8-high-dimensional-probability/08-gaussian-comparison/05-gcp-gordon.md
source_hash: "efbc2189"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir matrisin en küçük tekil değeri, $y$ üzerinden alınan bir maksimumun $x$ üzerinden minimumudur (Kısım 8.6). Bu yüzden böyle sayıları da karşılaştırmak isteriz. $X = (X_{ij})$, birlikte $\mathbb{R}^{mn}$ içinde merkezlenmiş bir Gauss vektörü oluşturan rastgele değişkenlerin $m$ satırlı ve $n$ sütunlu bir tablosu olsun. Her satırda maksimumu, sonra da satırlar üzerinden minimumu alırız. $\min_i \max_j X_{ij}$ sayısı, bir satırın elemanları birbirinden uzaklaşınca büyür, satırlar birbirinden uzaklaşınca küçülür. Bunu kesin hâle getiren sonuç **Gordon eşitsizliği**dir (Gordon's inequality).

::: theorem thm:gcp-gordon (Gordon eşitsizliği) {lean="none: not in Mathlib"}
$X$ ve $Y$, $m$ satırlı ve $n$ sütunlu merkezlenmiş Gauss tabloları olsun ve bütün $i, k \le m$ ve $j, l \le n$ için şunlar sağlansın:

1. $\mathbb{E} X_{ij}^2 = \mathbb{E} Y_{ij}^2$;
2. bir satırın içinde $\lVert X_{ij} - X_{il} \rVert_{L^2} \le \lVert Y_{ij} - Y_{il} \rVert_{L^2}$;
3. iki satır için, $\lVert X_{ij} - X_{kl} \rVert_{L^2} \ge \lVert Y_{ij} - Y_{kl} \rVert_{L^2}$, burada $i \ne k$.

O zaman $\min_i \max_j X_{ij}$, dağılım anlamında $\min_i \max_j Y_{ij}$ değişkeninin altındadır ve şu sağlanır:
$$ \mathbb{E} \min_i \max_j X_{ij} \le \mathbb{E} \min_i \max_j Y_{ij} . $$ {#eq:gcp-gordon}
:::

::: proof
$X$ ve $Y$'yi bağımsız alabiliriz. $\tau \in \mathbb{R}$ sayısını sabit tutalım, $\chi$, @thm:gcp-slepian ispatındaki fonksiyon olsun ve $r > 0$ için $\chi_r(s) = \chi(r(s - \tau))$ diyelim. Sayılardan oluşan bir $x$ tablosu için şunları tanımlayalım:
$$ q_i(x) = 1 - \prod_{j=1}^n \chi_r(x_{ij}) , \qquad f(x) = \prod_{i=1}^m q_i(x) . $$
O zaman $0 \le q_i \le 1$ olur ve $f$ ile $1$ ve $2$ mertebeli türevleri sınırlıdır. $\chi_r \ge 0$ ve $\chi_r' \le 0$ olduğundan her $\partial_{ij} q_i$ en az $0$'dır; burada $\partial_{ij}$, $x_{ij}$ değişkenine göre türevdir. İkinci türevlerin işaretleri şöyledir:

- Bir satırın içinde, $j \ne l$ için, $\partial_{ij} \partial_{il} q_i = - \chi_r'(x_{ij}) \, \chi_r'(x_{il}) \prod_{h \ne j, l} \chi_r(x_{ih})$ türevi en çok $0$'dır. $f$'nin öteki çarpanları en az $0$'dır, dolayısıyla $\partial_{ij} \partial_{il} f \le 0$ olur.
- İki satır için, $i \ne k$ olmak üzere, $\partial_{ij} \partial_{kl} f$ türevi $\partial_{ij} q_i \ge 0$, $\partial_{kl} q_k \ge 0$ ve öteki $q_h \ge 0$ çarpanlarının çarpımıdır. Dolayısıyla en az $0$'dır.

Varyanslar aynı olduğundan, varsayım 2 ve 3 şunu söyler: $\mathbb{E} X_{ij} X_{il} \ge \mathbb{E} Y_{ij} Y_{il}$ ve $\mathbb{E} X_{ij} X_{kl} \le \mathbb{E} Y_{ij} Y_{kl}$, burada ikincisinde $i \ne k$. Dolayısıyla @eq:gcp-interpolation içindeki toplamın her terimi en çok $0$'dır ve aynı elemanın iki kez geçtiği terimler $0$'dır. Buradan $\mathbb{E} f(X) \le \mathbb{E} f(Y)$ elde edilir.

$r \to \infty$ için $\prod_j \chi_r(x_{ij})$ çarpımı, $\max_j x_{ij} \le \tau$ ise $1$'e, aksi hâlde $0$'a yakınsar. Dolayısıyla $f$, $\{ \min_i \max_j x_{ij} > \tau \}$ kümesinin gösterge fonksiyonuna yakınsar ve baskın yakınsaklık şunu verir:
$$ \mathbb{P}\big( \min_i \max_j X_{ij} > \tau \big) \le \mathbb{P}\big( \min_i \max_j Y_{ij} > \tau \big) . $$ {#eq:gcp-gordon-law}
Beklenen değerler vardır, çünkü @eq:gcp-gordon eşitsizliğinin her bir tarafının mutlak değeri, en çok bütün $\mathbb{E} \lvert X_{ij} \rvert$ ya da bütün $\mathbb{E} \lvert Y_{ij} \rvert$ sayılarının toplamı kadardır.
:::

Tek satırlı bir tabloda varsayım 3 yoktur ve teorem bu durumda @thm:gcp-slepian içindeki, maksimumun dağılımı hakkındaki önermedir. Tek sütunlu bir tabloda gerçek anlamda bir varsayım 2 yoktur. Orada değişkenler birbirinden daha uzak olduğunda minimum daha küçüktür ve bu, $-X$ ve $-Y$ için Slepian eşitsizliğidir.

::: example ex:gcp-table (İki satırlı ve iki sütunlu üç tablo)
$g_1, \ldots, g_4$ bağımsız standart Gauss değişkenleri olsun. Şu tabloları alalım:
$$ X = \begin{pmatrix} g_1 & g_1 \\ g_2 & g_2 \end{pmatrix} , \qquad Y = \begin{pmatrix} g_1 & g_2 \\ g_3 & g_4 \end{pmatrix} , \qquad W = \begin{pmatrix} g_1 & g_2 \\ g_1 & g_2 \end{pmatrix} . $$
$X$'ten $Y$'ye geçerken bir satırın elemanları birbirinden uzaklaşır ve satırlar arasında hiçbir şey değişmez. Dolayısıyla $X$ ve $Y$ varsayımları sağlar. $Y$'den $W$'ye geçerken bir sütunun elemanları bir araya gelir, dolayısıyla $Y$ ve $W$ de varsayımları sağlar. $\min_i \max_j$ sayısının beklenen değerleri şunlardır: $\mathbb{E} \min(g_1, g_2) = -0.564$ ($X$ için), sayısal bir integrasyonla $0.099$ ($Y$ için) ve $\mathbb{E} \max(g_1, g_2) = 0.564$ ($W$ için).
:::

::: pitfall pit:gcp-rows (Varsayımların yönü)
Varsayım 3'teki yön, varsayım 2'deki yönün tersidir. $X$'in bütün uzaklıkları en çok $Y$'nin uzaklıkları kadarsa, maksimumların minimumu için hiçbir sonuç çıkmaz. @ex:gcp-table içinde $X$'in ve $W$'nin bütün uzaklıkları en çok $Y$'nin uzaklıkları kadardır. Ama $X$ için bulunan sayı $Y$ için bulunandan daha küçük, $W$ için bulunan sayı ise daha büyüktür.
:::

::: check chk:gcp-gordon
1. $-X$ ve $-Y$ tablolarını kullanırsak, @thm:gcp-gordon bize $\mathbb{E} \max_i \min_j X_{ij}$ için ne verir?
2. Tek elemanlı tablolar varsayım 2 ve 3'ü sağlar. Varyanslar farklıysa @eq:gcp-gordon-law eşitsizliğinin bu tablolar için geçerli olmadığını gösterin.
:::
