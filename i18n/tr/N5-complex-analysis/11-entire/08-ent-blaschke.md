---
title: Blaschke çarpımları
source: content/N5-complex-analysis/11-entire/08-ent-blaschke.md
source_hash: "3cdc478a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim disk $\mathbb{D}$ üzerinde $\varphi_a(z) = \frac{z - a}{1 - \bar a z}$ [[disc-automorphism]], $z - a$ çarpanının rolünü oynar. Tek sıfırı $a$ noktasındadır ve çember üzerinde modülü $1$'dir. Bu tür çarpanların çarpımları, disk üzerinde, verilen sıfırlara sahip ve çember üzerinde modülü $1$ olan fonksiyonlar verir.

## Sonlu çarpımlar

::: definition def:ent-blaschke (Blaschke çarpımı)
$n \ge 1$ dereceli bir **sonlu Blaschke çarpımı**, şu biçimde bir fonksiyondur:
$$ B(z) = e^{i\theta} \prod_{k=1}^{n} \frac{z - a_k}{1 - \bar a_k z} , \qquad a_1, \dots, a_n \in \mathbb{D}, \quad \theta \in \mathbb{R} . $$ {#eq:ent-blaschke}
$\mathbb{D} \setminus \{0\}$ içinde bir $a_1, a_2, \dots$ dizisi ve $m \ge 0$ için sonsuz **Blaschke çarpımı** (Blaschke product) şudur:
$$ B(z) = z^m \prod_{n=1}^{\infty} \frac{|a_n|}{a_n} \, \frac{a_n - z}{1 - \bar a_n z} , $$ {#eq:ent-blaschke-infinite}
bu tanım çarpımın yakınsadığı durumda geçerlidir.
:::

::: lean def:ent-blaschke
:::

Sonlu bir Blaschke çarpımı, $R > 1$ olmak üzere $D(0, R)$ diski üzerinde holomorftur, $a_k$ sıfırlarına sahiptir ve @prop:conf-phi gereğince çember üzerinde $|B| = 1$'dir. Maksimum modül ilkesine göre $\mathbb{D}$ üzerinde $|B| < 1$'dir. $n = 1$ için sonlu Blaschke çarpımları diskin otomorfizmalarıdır (@thm:conf-disc-automorphisms). @fig:ent-blaschke içindeki resim, üçüncü dereceden bir örneği gösteriyor.

::: figure fig:ent-blaschke {fig=n5-ent-blaschke width=0.42}
Sıfırları $0.5$, $-0.4 + 0.4i$ ve $-0.2 - 0.6i$ (noktalar) olan üçüncü dereceden $B$ Blaschke çarpımının $|B| = 0.05$, $0.15$, $0.4$ ve $0.8$ seviye eğrileri. İki küçük seviyede eğri, her sıfırın çevresinde bir tane olmak üzere üç kapalı parçadan oluşur. $|B| = 0.4$ ve $0.8$ eğrileri üç sıfırı da çevreleyen tek birer kapalı eğridir ve ikincisi, $|B| = 1$ olan birim çembere yakındır.
:::

Bu türden fonksiyonlar yalnızca sonlu Blaschke çarpımlarıdır.

::: corollary cor:ent-finite-blaschke (Çember üzerinde modülü 1 olan disk dönüşümleri) {lean="none: needs a product over the zeros in the disc and a count of the solutions; the proof is long"}
$f$, $\bar{\mathbb{D}}$ üzerinde sürekli, $\mathbb{D}$ üzerinde holomorf olsun ve $|z| = 1$ için $|f(z)| = 1$ olsun. O zaman $f$, modülü $1$ olan bir sabittir ya da sonlu bir Blaschke çarpımıdır. $n$ dereceli bir sonlu Blaschke çarpımı, her $w \in \mathbb{D}$ değerini $\mathbb{D}$ içinde mertebeleri sayarak tam $n$ kez alır.
:::

::: proof
Süreklilik gereğince $1 - \delta \le |z| \le 1$ dairesel halkasında $|f| > \frac{1}{2}$'dir. Dolayısıyla $f$'nin sıfırları kompakt $|z| \le 1 - \delta$ diskinde bulunur. $f$ her yerde $0$ olmadığından sıfırlar yalıtılmıştır (@prop:cif-zeros-isolated), yani sonlu sayıdadır. Hiç sıfır yoksa $B = 1$ alın. Aksi hâlde $B$, $f$'nin sıfırlarına mertebeleri kadar tekrarlanarak sahip olan sonlu Blaschke çarpımı olsun ve $\theta = 0$ alın.

$f/B$ ve $B/f$ oranları, @prop:cif-factor gereğince sıfırlarda kaldırılabilir tekil noktalara sahiptir ve $\mathbb{D}$ içinde sıfırı yoktur. Bunlar $\bar{\mathbb{D}}$ üzerinde süreklidir ve çember üzerinde modülleri $1$'dir. Maksimum modül ilkesi (@cor:cif-maximum-boundary) gereğince $\mathbb{D}$ üzerinde $|f/B| \le 1$ ve $|B/f| \le 1$'dir. Böylece $|f/B| = 1$ olur ve @prop:hol-modulus-constant gereğince $f/B$ bir $e^{i\theta}$ sabitidir.

$B$'nin derecesi $n$ ve $|w| < 1$ olsun. $1$'e yakın $|z| = r$ çemberi üzerinde $|B| \to 1$ olduğundan $|B| > |w|$'dir. [[rouche-theorem]] (@thm:argp-rouche) gereğince $B - w$ ve $B$, $D(0, r)$ içinde aynı sayıda sıfıra sahiptir. Bu sayı, $1$'e yakın $r$ için $n$'dir.
:::

Demek ki sonlu Blaschke çarpımları, $\mathbb{D}$'yi $\mathbb{D}$ üzerine gönderen, çembere kadar sürekli olan ve çemberi kendisine götüren dönüşümlerdir. $n$ dereceli bir polinom $\mathbb{C}$'yi $\mathbb{C}$ üzerine $n$ katlı olarak gönderir; $n$ dereceli bir sonlu Blaschke çarpımı da $\mathbb{D}$ için aynısını yapar.

## Sınırlı fonksiyonların sıfırları

$\mathbb{D}$ üzerinde sınırlı bir holomorf fonksiyonun sonsuz sayıda sıfırı olabilir, ama bu sıfırlar çembere çok yavaş yaklaşamaz. Jensen formülü kesin koşulu verir.

::: theorem thm:ent-blaschke-condition (Blaschke koşulu) {lean="none: infinite Blaschke products are not in Mathlib; the proof is long"}
1. $f$, $\mathbb{D}$ üzerinde holomorf ve sınırlı olsun, her yerde $0$ olmasın ve $a_1, a_2, \dots$ da mertebeleri kadar tekrarlanan sıfırları olsun. O zaman $\sum_n (1 - |a_n|) < \infty$'dir.
2. $a_n \in \mathbb{D} \setminus \{0\}$ ve $\sum_n (1 - |a_n|) < \infty$ olsun. O zaman @eq:ent-blaschke-infinite çarpımı $\mathbb{D}$ üzerinde yerel düzgün yakınsar. $B$'nin sıfırları, mertebesi $m$ olan $0$ noktası ve $a_n$ noktalarıdır ve $\mathbb{D}$ üzerinde $|B| < 1$'dir.
:::

İspatın ana hatlarını verelim. Madde 1 için $f$'yi $z^k$ ile ve bir sınırla bölün, böylece $|f| \le 1$ ve $f(0) \ne 0$ olsun. O zaman @eq:ent-jensen her $r < 1$ için $\sum_{|a_n| < r} \log \frac{r}{|a_n|} \le -\log |f(0)|$ verir ve $\log \frac{1}{x} \ge 1 - x$ eşitsizliği koşulu verir. Madde 2 için $|z| \le r$ üzerinde $a$'ya karşılık gelen çarpan $1$'den en çok $\frac{1 + r}{1 - r} (1 - |a|)$ kadar farklıdır ve @thm:ent-product-holomorphic uygulanır.

$\frac{|a_n|}{a_n}$ çarpanı her çarpanı $0$'da pozitif yapar; bu çarpan olmazsa çarpım ıraksayabilir. $1 - \frac{1}{n^2}$ sıfırları koşulu sağlar, $1 - \frac{1}{n}$ sıfırları sağlamaz. Dolayısıyla $\mathbb{D}$ üzerinde $0$'dan başka hiçbir sınırlı holomorf fonksiyon, $1 - \frac{1}{n}$ noktalarının hepsinde sıfır olamaz. Oysa bir tam fonksiyon, yığılma noktası olmayan herhangi bir sıfır kümesine sahip olabilir. N7'de Blaschke çarpımları, sınırlı her holomorf fonksiyonu sıfırlarına ve sıfırı olmayan bir çarpana ayırır.

::: check chk:ent-blaschke
1. Sıfırları $0$ ve $\frac{1}{2}$ olan ve $B'(0) > 0$ koşulunu sağlayan ikinci dereceden sonlu Blaschke çarpımını bulun.
2. $B$ sonlu bir Blaschke çarpımı ise $|z| \to 1$ iken $|B(z)| \to 1$ olduğunu gösterin.
3. $\mathbb{D}$ üzerinde sınırlı bir holomorf fonksiyonun her $n \ge 1$ için $1 - 2^{-n}$ sıfırları olabilir mi?
:::
