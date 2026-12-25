---
title: Nakayama lemması
source: content/A6-modules/12-jacobson-radical/03-jrad-nakayama.md
source_hash: "f35c79ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Lemma

İki yanlı bir $I$ ideali ve bir sol $M$ modülü için, $a_i \in I$ olmak üzere $\sum a_i m_i$ biçimindeki sonlu toplamların $IM$ kümesi bir alt modüldür (@sec:lmod-carry-over).

::: theorem thm:jrad-nakayama (Nakayama lemması)
$M$, sonlu üreteçli bir sol $R$-modülü ve $J = J(R)$ olsun.

1. $JM = M$ ise $M = 0$ olur.
2. $N$, $N + JM = M$ koşulunu sağlayan bir alt modül ise $N = M$ olur.
:::

::: proof
1. $M \neq 0$ olsun ve $n \geq 1$ en küçük olacak biçimde $m_1, \dots, m_n$ üreteçlerini alalım. $m_1 \in JM$ olur ve $JM$'nin her elemanı, $a_k \in J$ ve $y_k$, $m_i$'lerin bir bileşimi olmak üzere $\sum a_k y_k$ biçiminde bir toplamdır. $J$ iki yanlı olduğundan (@thm:jrad-characterizations) bütün $r_i \in J$ olmak üzere $m_1 = r_1 m_1 + \dots + r_n m_n$ elde ederiz. Yani $(1 - r_1) m_1 = r_2 m_2 + \dots + r_n m_n$ olur. @thm:jrad-characterizations gereğince $1 - r_1$ bir tersinir elemandır. Bu durumda $m_1$, $m_2, \dots, m_n$'nin bir bileşimidur ve bu $n - 1$ eleman $M$'yi üretir. Bu, $n$'nin seçimiyle çelişir.

2. $M/N$ sonlu üreteçlidir ve $J(M/N) = (JM + N)/N = M/N$ olur. Madde 1 gereğince $M/N = 0$ olur.
:::

::: lean thm:jrad-nakayama
:::

Buna **Nakayama lemması** (Nakayama's lemma) denir. İspat, @exr:proj-kaplansky alıştırmasını yerel değişmeli halkalardan her halkaya genişletir.

Lemma için sonlu üreteçlilik gerekir. $R = \mathbb{Z}_{(p)}$ olsun, yani paydası $p$'ye bölünmeyen $a/b$ kesirleri. $R$ yerel olduğundan radikali $p\mathbb{Z}_{(p)}$'dir. $M = \mathbb{Q}$ modülü için $x = p \cdot (x/p)$ olduğundan $pM = M$ olur. Böylece $J(R)M = M$ ve $M \neq 0$ olur. Burada $\mathbb{Q}$, $\mathbb{Z}_{(p)}$ üzerinde sonlu üreteçli değildir. Sonlu sayıda kesir için, her birinin $p^e$ katının paydasında $p$ bulunmayacak bir $e$ vardır. Aynısı bunların bileşimleri için de geçerlidir, dolayısıyla $1/p^{e+1}$ bunlardan biri değildir.

## Üreteçleri kaldırma

::: corollary cor:jrad-lift-generators (Radikal modülünde üreteçler)
$M$ sonlu üreteçli olsun ve $m_1, \dots, m_n \in M$ elemanlarının görüntüleri $M/J(R)M$'yi üretsin. O zaman $m_1, \dots, m_n$, $M$'yi üretir.
:::

::: proof
$N = Rm_1 + \dots + Rm_n$ olsun. Her $m \in M$, $J(R)M$ modülünde $\sum r_i m_i$'ye eşittir, dolayısıyla $N + J(R)M = M$ olur. @thm:jrad-nakayama gereğince $N = M$ olur.
:::

::: lean cor:jrad-lift-generators
:::

$J(R) = (2)$ olan $R = \mathbb{Z}/4$ halkasını ve $M = R^2$ modülünü alalım (@fig:jrad-nakayama). O zaman $JM = 2M$'nin $4$ elemanı vardır ve $M/JM \cong (\mathbb{Z}/2)^2$ olur. $u = (1, 2)$ ve $v = (2, 3)$ elemanları, $(\mathbb{Z}/2)^2$'yi üreten $(1, 0)$ ve $(0, 1)$'e gider. Dolayısıyla $u$ ve $v$, $M$'yi üretir. Gerçekten de sütunları $u$ ve $v$ olan matrisin determinantı $3 - 4 = -1$'dir ve bu, $\mathbb{Z}/4$'ün tersinir bir elemanıdır. İdealin radikalin içinde olması gerekir. $M = \mathbb{Z}$ için $3$'ün görüntüsü $M/5M$'yi üretir, ama $3$, $\mathbb{Z}$'yi üretmez. Burada $5\mathbb{Z} \not\subseteq J(\mathbb{Z}) = 0$ olur.

::: figure fig:jrad-nakayama {fig=a6-jrad-nakayama width=0.85}
Solda: $M = (\mathbb{Z}/4)^2$'nin $16$ elemanı; $JM = 2M$'nin $4$ elemanı vurgu renginde. Sağda: $M/JM \cong (\mathbb{Z}/2)^2$ bölüm modülü. $u = (1, 2)$ ve $v = (2, 3)$ elemanları bölüm modülünün $(1, 0)$ ve $(0, 1)$ tabanına gider, dolayısıyla $M$'yi üretirler.
:::

## Yerel halka üzerinde minimal üreteç kümeleri

$M$'nin bir üreteç kümesi, hiçbir has alt kümesi $M$'yi üretmiyorsa minimaldir. $\mathbb{Z}$ üzerinde $\{1\}$ ve $\{2, 3\}$ kümelerinin ikisi de $\mathbb{Z}$'nin minimal üreteç kümeleridir ve eleman sayıları farklıdır. Yerel halka üzerinde bu olamaz.

::: proposition prop:jrad-minimal-generators (Minimal üreteç kümeleri) {lean="none: this library has not stated the minimal generating sets and the bases yet"}
$R$, $\mathfrak{m} = J(R)$ ve $D = R/\mathfrak{m}$ olan yerel bir halka olsun ve $M$ sonlu üreteçli olsun. O zaman $M/\mathfrak{m}M$, $D$ bölme halkası üzerinde sonlu $d$ boyutlu bir vektör uzayıdır. Sonlu bir $m_1, \dots, m_n$ kümesi, ancak ve ancak görüntüleri $M/\mathfrak{m}M$'nin bir tabanını oluşturuyorsa $M$'nin minimal üreteç kümesidir. Dolayısıyla her minimal üreteç kümesinin $d$ elemanı vardır.
:::

::: proof
$\mathfrak{m}$ ideali $M/\mathfrak{m}M$'yi sıfırlar, dolayısıyla $M/\mathfrak{m}M$ bir $D$-modülüdür ve $M$'nin üreteçleri nasıl seçilirse seçilsin görüntüleri onu gerer. $m_1, \dots, m_n$ bir minimal üreteç kümesi olsun. Görüntüler bu uzayı gerer. Bağımlı olsalardı, bir görüntü diğerlerinin gerdiği uzayda yer alırdı. O zaman diğerleri $M/\mathfrak{m}M$'yi gerer ve @cor:jrad-lift-generators gereğince $M$'yi üretirdi. Bu, minimalliğe aykırıdır. Demek ki görüntüler bir taban oluşturur. Tersine, görüntüler bir taban oluşturuyorsa, @cor:jrad-lift-generators gereğince $m_i$'ler $M$'yi üretir. Bir has alt kümenin görüntüleri bu uzayı germez, dolayısıyla o alt küme $M$'yi üretmez. @thm:lmod-ibn-division gereğince bir $D$-vektör uzayının bütün tabanlarının eleman sayısı aynıdır.
:::

$R = k[[x, y]]$ halkasında tersinir elemanlar sabit terimi $\neq 0$ olan serilerdir, dolayısıyla $R$ yereldir ve $\mathfrak{m} = (x, y)$ olur. $I = (x^2, xy, y^2)$ olsun. O zaman $\mathfrak{m}I$, derecesi $3$'ten küçük terimi olmayan serilerin kümesidir ve $I/\mathfrak{m}I$'nin tabanı $x^2$, $xy$, $y^2$'dir. Dolayısıyla $I$'nın her minimal üreteç kümesinin $3$ elemanı vardır. $\{x^2, xy, y^2, x^2 + y^3\}$ kümesi $I$'yı üretir ama minimal değildir, çünkü $x^2 + y^3$ ve $x^2$ aynı görüntüye sahiptir.

## Yerel halka üzerinde projektif modüller

::: proposition prop:jrad-local-free (Yerel halka üzerinde projektif modüller serbesttir)
$R$ yerel bir halka olsun. Sonlu üreteçli her projektif sol $R$-modülü $P$ serbesttir.
:::

::: proof
$\mathfrak{m} = J(R)$ ve $D = R/\mathfrak{m}$ olsun ve görüntüleri $P/\mathfrak{m}P$'nin bir tabanını oluşturan $x_1, \dots, x_n \in P$ elemanlarını seçelim. $p : R^n \to P$, $e_i$'yi $x_i$'ye göndersin. @cor:jrad-lift-generators gereğince $p$ örtendir. $P$ projektif olduğundan $p$ parçalanır (@thm:proj-equivalent), yani $K = \ker p$ olmak üzere $R^n \cong P \oplus K$ olur. O zaman $K$, $R^n$'nin izdüşüm altındaki görüntüsü olarak sonlu üreteçlidir. $\mathfrak{m}$ modülünde indirgemek $D^n \cong P/\mathfrak{m}P \oplus K/\mathfrak{m}K$ verir. Boyutlar $n = n + \dim_D K/\mathfrak{m}K$ verir, dolayısıyla $K = \mathfrak{m}K$ olur. @thm:jrad-nakayama gereğince $K = 0$ olur ve $p$ bir izomorfizmadır.
:::

::: lean prop:jrad-local-free
:::

Yerellik koşulu olmazsa önerme geçersizdir. Yerel olmayan $T_2(k)$ halkasında ilk sütun $T_2(k) E_{11} = k E_{11}$ halkanın bir direkt toplam terimidir, dolayısıyla projektiftir. Boyutu $1$'dir, serbest bir $T_2(k)^n$ modülünün boyutu ise $3n$'dir.

::: check chk:jrad-nakayama
1. $(3, 1)$ ve $(1, 3)$, $(\mathbb{Z}/9)^2$'yi üretir mi?
2. $\mathbb{Z}_{(3)}$ üzerinde $\{2, 3\}$ halkanın minimal bir üreteç kümesi midir? Bir minimal üreteç kümesinin kaç elemanı vardır?
3. $k[[x]]$ halkasının $(x^2, x^3)$ idealinin bir minimal üreteç kümesini bulun.
:::
