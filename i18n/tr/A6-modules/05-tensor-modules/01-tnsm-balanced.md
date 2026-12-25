---
title: Dengeli dönüşümler
source: content/A6-modules/05-tensor-modules/01-tnsm-balanced.md
source_hash: "90f1a924"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Vektör uzaylarından modüllere

A2, Bölüm 11, bir $F$ cismi üzerindeki iki vektör uzayının [[tensor-product|tensör çarpımı]] $V \otimes W$'yi kurdu. Her çift doğrusal $\beta : V \times W \to U$ dönüşümü, $\tilde\beta(v \otimes w) = \beta(v, w)$ olacak biçimde tek bir $\tilde\beta : V \otimes W \to U$ doğrusal dönüşümüyle çarpanlarına ayrılır (@def:tp-tensor-product). $V$ ve $W$'nin tabanları $e_1, \dots, e_m$ ve $f_1, \dots, f_n$ ise $mn$ tane $e_i \otimes f_j$ tensörü $V \otimes W$'nin bir tabanıdır (@thm:tp-basis).

Bir modülün genellikle tabanı yoktur ve tensör çarpımı çok daha küçük olabilir. $\mathbb{Z}$ üzerinde bir örnek için, $\beta : \mathbb{Z}/4 \times \mathbb{Z}/6 \to A$ dönüşümü bir $A$ değişmeli grubuna giden ve her değişkende toplamsal olan bir dönüşüm olsun ve $g = \beta(1, 1)$ alın. Toplamsallık $\beta(a, b) = ab\, g$ verir. Ayrıca $4g = \beta(4, 1) = \beta(0, 1) = 0$ ve $6g = \beta(1, 6) = \beta(1, 0) = 0$ olduğundan $2g = 6g - 4g = 0$ olur. Demek ki $\beta(a, b)$ yalnızca $ab \bmod 2$'ye bağlıdır.

$\mathbb{Z}/4 \times \mathbb{Z}/6$'dan $\mathbb{Z}/2$'ye giden $\mu(a, b) = ab \bmod 2$ dönüşümü iyi tanımlıdır. $a$'yı $4$'ün bir katı kadar ya da $b$'yi $6$'nın bir katı kadar değiştirmek $ab$'yi bir çift sayı kadar değiştirir. Dönüşüm her değişkende toplamsaldır. Her $\beta$, $h \circ \mu$ biçimindedir. Burada $h : \mathbb{Z}/2 \to A$, $h(1) = g$ olan homomorfizmadır ve $2g = 0$ olduğundan vardır. Yani $\mu$ bu türün en genel dönüşümüdür ve $4 \cdot 6 = 24$ olmasına rağmen $\mathbb{Z}/4$ ile $\mathbb{Z}/6$'nın tensör çarpımı $\mathbb{Z}/2$ olacaktır (@sec:tnsm-over-z içindeki @prop:tnsm-cyclic-groups).

Bir $R$ halkası üzerinde iki şey değişir. $M \times N$ üzerindeki dönüşümler bir değişmeli grupta değer alır. $R$ değişmeli olmadığında $R$, $M$ üzerinde sağdan, $N$ üzerinde soldan etki etmelidir. @fig:tnsm-opening ile gösterilen evrensel özelliği @sec:tnsm-construction ispatlar.


## Dengeli dönüşümler

$M_R$ diye yazılan bir $M$ sağ $R$-modülünün, $m(rs) = (mr)s$ koşulunu sağlayan bir $M \times R \to M$ etkisi vardır (@def:lmod-right-module).

::: definition def:tnsm-balanced-map (Dengeli dönüşüm)
$R$ bir halka, $M$ bir sağ $R$-modül, $N$ bir sol $R$-modül ve $A$ bir değişmeli grup olsun. Her $m, m' \in M$, $n, n' \in N$ ve $r \in R$ için aşağıdakiler sağlanıyorsa $\beta : M \times N \to A$ dönüşümüne **dengeli dönüşüm** (balanced map) ya da $R$-dengeli dönüşüm denir:

1. $\beta(m + m', n) = \beta(m, n) + \beta(m', n)$;
2. $\beta(m, n + n') = \beta(m, n) + \beta(m, n')$;
3. $\beta(mr, n) = \beta(m, rn)$.
:::

::: lean def:tnsm-balanced-map
:::

1 ve 2. kurallar, $\beta$'nın her değişkende toplamsal olduğunu söyler. Bu kurallar $\beta(0, n) = \beta(m, 0) = 0$ ve her $k$ tam sayısı için $\beta(km, n) = k\, \beta(m, n) = \beta(m, kn)$ eşitliklerini verir. 3. kural bir skaleri virgülün öbür yanına taşır.

::: example ex:tnsm-balanced (Dört dengeli dönüşüm)
1. Etki. $R$ kendi üzerinde sağdan etki etsin ve $N$ bir sol $R$-modül olsun. $R \times N \to N$, $(r, n) \mapsto rn$ dönüşümü dengelidir: 1 ve 2. kurallar $N$'nin dağılma özellikleridir, 3. kural ise $(rs)n = r(sn)$'dir.
2. Satırlar ve sütunlar. $M = R^{1 \times d}$, $R$ üzerindeki satır vektörleri olsun; $(x_1, \dots, x_d)r = (x_1 r, \dots, x_d r)$ ile bir sağ modüldür. $N = R^{d \times 1}$ ise sütun vektörleri olsun; bir sol modüldür. $\beta(x, y) = \sum_i x_i y_i$ çarpımı dengelidir, çünkü $\sum_i (x_i r) y_i = \sum_i x_i (r y_i)$. Bu, kuaterniyonlar $\mathbb{H}$ gibi her halka üzerinde geçerlidir.
3. $\mathbb{Z}$ üzerinde. $r = k$ için 3. kural, 1 ve 2. kurallardan çıkar. Yani $\mathbb{Z}$-dengeli dönüşüm, yukarıdaki $\mu$ gibi her değişkende toplamsal olan bir dönüşümdür.
4. Etkisi olmayan bir hedef. $\beta : \mathbb{C} \times \mathbb{C} \to \mathbb{R}$, $\beta(z, w) = \operatorname{Re}(zw)$ dönüşümü $\mathbb{C}$-dengelidir, çünkü $\operatorname{Re}((zr)w) = \operatorname{Re}(z(rw))$. Ama $i$ çarpanı dışarı çıkmaz: $\beta(i, 1) = 0$, oysa $i\,\beta(1, 1) = i$.
:::

$R$ değişmeli olduğunda, bir $R$-modülü $P$'ye giden bir [[bilinear-map|çift doğrusal dönüşüm]] $\beta : M \times N \to P$ dengelidir, çünkü $\beta(mr, n) = r\beta(m, n) = \beta(m, rn)$. Bunun karşıtının geçerli olmadığını 4. madde gösterir.

## Yanlar neden önemli

Değişmeli bir halka üzerinde bir sol modül aynı zamanda $mr = rm$ ile bir sağ modüldür. Aksi hâlde bu kural bozulur: $m(rs) = (rs)m$ ile $(mr)s = s(rm) = (sr)m$, $rs \neq sr$ olduğunda farklıdır. Bir sağ $R$-modül, karşıt halka $R^{\mathrm{op}}$ üzerinde bir sol modüldür (@def:lmod-opposite-ring, @prop:lmod-right-is-left).

İki sol modül alıp neden $\beta(rm, n) = \beta(m, rn)$ koşulunu istemeyelim? $\beta$ her değişkende toplamsal olsun ve bu kuralı sağlasın; önce $r$'yi, sonra $s$'yi virgülün öbür yanına taşıyın:
$$ \beta((rs)m, n) = \beta(r(sm), n) = \beta(sm, rn) = \beta(m, s(rn)) = \beta(m, (sr)n). $$
Kuralı $rs$'ye bir kez uygulamak $\beta((rs)m, n) = \beta(m, (rs)n)$ verir. Çıkarın: her $m$, $n$, $r$ ve $s$ için $\beta(m, (rs - sr)n) = 0$ olur. Kuaterniyonlarda $ij - ji = 2k$ tersinirdir, dolayısıyla her $n$, $n' = (2k)^{-1} n$ ile $(ij - ji)n'$ biçimindedir ve $\beta(m, n) = 0$ olur. Yani $\mathbb{H}$ üzerinde, iki modül de solda olduğunda, böyle tek dönüşüm $0$ dönüşümüdür.

$M$ sağdayken aynı hesap hiçbir koşul vermez:
$$ \beta(m(rs), n) = \beta((mr)s, n) = \beta(mr, sn) = \beta(m, r(sn)) = \beta(m, (rs)n), $$
bu da $rs$ skaleri için 3. kuraldır. $\beta(m, n)$'yi bir $m \cdot n$ çarpımı olarak yazın. O zaman 3. kural, 2. maddedeki satır çarpı sütun gibi, $(m r) n = m (r n)$ birleşme özelliğidir. $M \otimes_R N$ tensör çarpımı bu çarpımların yaşadığı yerdir.

Genel olarak $M$ bir çift modül değilse $m \cdot n$'nin dışarıdan bir skaler katı yoktur (@def:lmod-bimodule).

::: check chk:tnsm-balanced
1. $\mathbb{Z}/4 \times \mathbb{Z}/6 \to \mathbb{Z}/3$, $(a, b) \mapsto ab \bmod 3$ dönüşümü iyi tanımlı mıdır?
2. $\mathbb{Z} \times \mathbb{Z}$ üzerinde $\beta(m, n) = m + n$ dönüşümünün dengeli olmadığını, $\beta(m, n) = 5mn$ dönüşümünün ise dengeli olduğunu gösterin.
3. $R = M_2(\mathbb{R})$ olsun; $M = \mathbb{R}^{1 \times 2}$ üzerinde $B \in R$ için etki $x \mapsto xB$, $N = \mathbb{R}^{2 \times 1}$ üzerinde etki $y \mapsto By$ olsun. $(x, y) \mapsto xy$ dönüşümünün $R$-dengeli olduğunu gösterin.
4. Her değişkende toplamsal olan her $\mathbb{Z}/2 \times \mathbb{Z}/3 \to A$ dönüşümünün $0$ olduğunu gösterin.
:::
