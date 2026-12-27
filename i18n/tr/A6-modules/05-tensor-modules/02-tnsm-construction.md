---
title: Yapı
source: content/A6-modules/05-tensor-modules/02-tnsm-construction.md
source_hash: "6ecfe6ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Serbest grup ve bağıntılar

$R$ bir halka, $M$ bir sağ $R$-modül ve $N$ bir sol $R$-modül olsun. A2'de olduğu gibi, dengeli dönüşümün kurallarını çiftlerin biçimsel toplamlarına uygularız.

$F$, $M \times N$ kümesi üzerindeki [[free-abelian-group|serbest Abel grubu]] olsun. Yani $F$, $[m, n]$ taban elemanlarına sahip serbest $\mathbb{Z}$-modüldür (@def:modh-free). $F$ içinde $[m + m', n]$ ile $[m, n] + [m', n]$ farklı elemanlardır.

$m, m' \in M$, $n, n' \in N$ ve $r \in R$ için şu elemanların hepsinin ürettiği alt grup $K \subseteq F$ olsun:
$$ [m + m', n] - [m, n] - [m', n], \qquad [m, n + n'] - [m, n] - [m, n'], \qquad [mr, n] - [m, rn] $$ {#eq:tnsm-relations}
Bunlar, @def:tnsm-balanced-map içindeki üç kuraldır ve $0$ olması gereken elemanlar olarak yazılmıştır.

::: definition def:tnsm-tensor-product (Modüllerin tensör çarpımı)
$R$ bir halka, $M$ bir sağ $R$-modül ve $N$ bir sol $R$-modül olsun. $M$ ile $N$'nin $R$ üzerindeki tensör çarpımı şu değişmeli gruptur:
$$ M \otimes_R N = F / K, $$
burada $F$, $M \times N$ üzerindeki serbest Abel grubu, $K$ ise @eq:tnsm-relations elemanlarının ürettiği alt gruptur. Bu gruba **modüllerin tensör çarpımı** (tensor product of modules) denir. $[m, n]$'nin sınıfı $m \otimes n$ diye yazılır ve $\otimes : M \times N \to M \otimes_R N$, $(m, n) \mapsto m \otimes n$ dönüşümüne tensör dönüşümü denir.
:::

::: lean def:tnsm-tensor-product
:::

Çoğu zaman $M \otimes N$ yazarız. $m \otimes n$ elemanları, A2'de olduğu gibi [[pure-tensor|saf tensörler]]dir (@def:tp-pure-tensor) ve $M \otimes_R N$'yi üretirler. $M \otimes_R N$ içinde şu eşitlikler geçerlidir:
$$ (m + m') \otimes n = m \otimes n + m' \otimes n, \qquad m \otimes (n + n') = m \otimes n + m \otimes n', \qquad mr \otimes n = m \otimes rn . $$
Demek ki tensör dönüşümü dengelidir. @def:tnsm-balanced-map sonrasında olduğu gibi, her $k$ tam sayısı için $0 \otimes n = m \otimes 0 = 0$ ve $(km) \otimes n = k(m \otimes n) = m \otimes (kn)$ olur. $-(m \otimes n) = (-m) \otimes n$ olduğundan her eleman $\sum_i m_i \otimes n_i$ biçiminde sonlu bir toplamdır.

::: example ex:tnsm-z2-z2 ($\mathbb{Z}/2 \otimes_{\mathbb{Z}} \mathbb{Z}/2$ grubu)
Burada $F \cong \mathbb{Z}^4$ grubunun tabanı $a, b \in \{0, 1\}$ için $[a, b]$ elemanlarıdır. $\mathbb{Z}$ üzerinde üçüncü tür bağıntı, ilk ikisinden çıkar (@ex:tnsm-balanced örneğindeki 3. madde). $[0 + 0, b] - [0, b] - [0, b] = -[0, b]$ bağıntısı $[0, b]$'yi $K$ içine koyar. Aynı yolla $[1, 0] \in K$ olur. Sonra $[1 + 1, 1] - [1, 1] - [1, 1] = [0, 1] - 2[1, 1]$ bağıntısı $2[1, 1]$'i $K$ içine koyar. Bu dört eleman, $F$ içinde indeksi $2$ olan bir $L \subseteq K$ alt grubunu gerer. $L$ modülünde her $[a, b]$, $ab\,[1, 1]$'e eşittir. Bu yüzden birinci ya da ikinci türden her bağıntı $[1, 1]$'in çift katıdır, çünkü $(a + a') \bmod 2 - a - a'$ ve $(b + b') \bmod 2 - b - b'$ çifttir. Böylece $K = L$ ve $\mathbb{Z}/2 \otimes \mathbb{Z}/2 = \{0, 1 \otimes 1\} \cong \mathbb{Z}/2$ olur (@fig:tnsm-construction).
:::

::: figure fig:tnsm-construction {fig=a6-tnsm-construction width=0.95}
$\mathbb{Z}/2 \otimes \mathbb{Z}/2$ için kurulum. Solda: $F = \mathbb{Z}^4$ serbest grubunun dört taban elemanı $[a, b]$. İçi boş olan üçü $K$ içindedir. Ortada: $[0, b]$, $[a, 0]$ ve $2[1, 1]$'i $K$ içine koyan üç bağıntı. Sağda: $F/K$ bölüm grubunun iki elemanı vardır: $0$ ve $1 \otimes 1$.
:::

Bir saf tensör, iki çarpanı da sıfırdan farklı olduğu hâlde $0$ olabilir: $\mathbb{Z}/2 \otimes \mathbb{Z}/3$ içinde $1 \otimes 1 = 3 \otimes 1 = 1 \otimes 3 = 1 \otimes 0 = 0$. Bir tensörün $0$ olmadığını ispatlamak için sıradaki teoreme ihtiyacımız var.

## Evrensel özellik

::: theorem thm:tnsm-universal (Tensör çarpımının evrensel özelliği)
$R$ bir halka, $M$ bir sağ $R$-modül ve $N$ bir sol $R$-modül olsun.

1. Her $A$ değişmeli grubu ve her $\beta : M \times N \to A$ dengeli dönüşümü için şu koşulu sağlayan tek bir $\tilde\beta : M \otimes_R N \to A$ grup homomorfizması vardır:
$$ \tilde\beta(m \otimes n) = \beta(m, n) \qquad \text{şu değerlerin her biri için: } m \in M, \ n \in N . $$ {#eq:tnsm-universal}
2. $T$, birinci maddedeki özelliğe sahip bir $\tau : M \times N \to T$ dengeli dönüşümü olan bir değişmeli grup olsun. O zaman $\varphi(m \otimes n) = \tau(m, n)$ koşuluyla verilen $\varphi : M \otimes_R N \to T$ homomorfizması bir izomorfizmadır.
:::

::: proof
1. Varlık. $F$ serbest olduğundan $\Phi([m, n]) = \beta(m, n)$ koşulunu sağlayan bir $\Phi : F \to A$ homomorfizması vardır (@thm:modh-free-universal). @def:tnsm-balanced-map içindeki 1'den 3'e kadar kurallar $\Phi$'nin $K$ üzerinde sıfır olduğunu söyler. Bu yüzden $\Phi$, @eq:tnsm-universal koşulunu sağlayan $\tilde\beta$'yı indükler (@thm:modh-isomorphism-theorems, $\mathbb{Z}$ üzerinde). Teklik. Saf tensörler $M \otimes_R N$'yi üretir ve @eq:tnsm-universal, $\tilde\beta$'yı onlar üzerinde belirler.

2. Birinci madde $\varphi$'yi verir. $T$'nin özelliği de $\psi(\tau(m, n)) = m \otimes n$ koşulunu sağlayan bir $\psi : T \to M \otimes_R N$ verir. O zaman $\psi\varphi$ her $m \otimes n$'yi sabit bırakır, bu yüzden birinci maddedeki teklikten $\psi\varphi = \mathrm{id}$ olur. Aynı yolla $\varphi\psi = \mathrm{id}$ olur.
:::

::: lean thm:tnsm-universal
:::

2\. maddenin ispatı @thm:tp-universal ispatıyla aynıdır. Örneğin $\mathbb{Z}/2 \times \mathbb{Z}/2$ kümesinden $\mathbb{Z}/2$'ye giden $(a, b) \mapsto ab$ dengeli dönüşümü $(1, 1)$'i $1$'e gönderir. Bu yüzden @ex:tnsm-z2-z2 içinde bulunduğu gibi $1 \otimes 1 \neq 0$ olur.

## Değişmeli halka üzerinde

$R$ değişmeli olduğunda her $R$-modül, $mr = rm$ ile aynı zamanda bir sağ modüldür.

::: proposition prop:tnsm-commutative (Değişmeli halka üzerinde tensör çarpımı)
$R$ değişmeli bir halka, $M$ ve $N$ birer $R$-modül olsun.

1. $M \otimes_R N$, $r(m \otimes n) = (rm) \otimes n = m \otimes (rn)$ ile bir $R$-modüldür.
2. Tensör dönüşümü $R$-çift doğrusaldır. Her $R$-modülü $P$ ve her $\beta : M \times N \to P$ çift doğrusal dönüşümü için @thm:tnsm-universal içindeki $\tilde\beta$ homomorfizması $R$-doğrusaldır.
:::

::: proof
1. $r \in R$ sabit olsun ve $\beta_r(m, n) = (rm) \otimes n$ alalım. Bu dönüşüm her değişkende toplamsaldır ve $s \in R$ için
$$ \beta_r(ms, n) = (rs)m \otimes n = (sr)m \otimes n = (rm)s \otimes n = (rm) \otimes sn = \beta_r(m, sn), $$
burada $rs = sr$ kullanıldı. Böylece @thm:tnsm-universal, $\lambda_r(m \otimes n) = (rm) \otimes n$ koşulunu sağlayan $\lambda_r$'yi verir ve $rx = \lambda_r(x)$ koyarız. Modül kuralları saf tensörler için geçerlidir ve iki taraf da $x$'te toplamsal olduğundan her $x$ için geçerlidir. Son olarak $(rm) \otimes n = mr \otimes n = m \otimes rn$ olur.
2. Birinci maddeye göre tensör dönüşümü çift doğrusaldır. $\beta$ çift doğrusalsa $\tilde\beta(r(m \otimes n)) = \beta(rm, n) = r\tilde\beta(m \otimes n)$ olur ve $\tilde\beta(rx) = r\tilde\beta(x)$ eşitliğinin iki tarafı da $x$'te toplamsaldır.
:::

::: lean prop:tnsm-commutative
:::

Demek ki bir cisim üzerinde $M \otimes_R N$, A2'deki tensör çarpımıdır (@def:tp-tensor-product).

## Çift modüller modül verir

$M$ üzerinde soldan ya da $N$ üzerinde sağdan ek bir etki, $M \otimes_R N$'yi bir modül yapar.

::: proposition prop:tnsm-bimodule (Çift modüller modül verir)
$R$, $S$ ve $T$ halka olsun. $M$ bir $(S, R)$-çift modül (@def:lmod-bimodule) ve $N$ bir sol $R$-modül olsun.

1. $M \otimes_R N$, $s(m \otimes n) = (sm) \otimes n$ ile bir sol $S$-modüldür.
2. $N$ bir $(R, T)$-çift modül ise $M \otimes_R N$, $(m \otimes n)t = m \otimes (nt)$ ile bir sağ $T$-modüldür ve birinci maddeyle birlikte bir $(S, T)$-çift modüldür.
:::

::: proof
1. $s \in S$ sabit olsun ve $\beta_s(m, n) = (sm) \otimes n$ alalım. Bu dönüşüm her değişkende toplamsaldır ve $(sm)r = s(mr)$ çift modül kuralı şunu verir:
$$ \beta_s(mr, n) = (s(mr)) \otimes n = ((sm)r) \otimes n = (sm) \otimes rn = \beta_s(m, rn). $$
Böylece @thm:tnsm-universal, $\lambda_s(m \otimes n) = (sm) \otimes n$ koşulunu sağlayan $\lambda_s$'yi verir. Modül kuralları @prop:tnsm-commutative ispatındaki gibi çıkar.
2. Aynı yolla $(m, n) \mapsto m \otimes (nt)$ dengelidir ve $T$'nin sağ etkisini verir. Saf tensörler üzerinde $(s(m \otimes n))t = (sm) \otimes (nt) = s((m \otimes n)t)$ olur, bu yüzden her yerde $(sx)t = s(xt)$ geçerlidir.
:::

::: lean prop:tnsm-bimodule
:::

Her $R$ halkası, iki yandan çarpmayla bir $(R, R)$-çift modüldür.

::: proposition prop:tnsm-unit (Halkayla tensör çarpımı)
$R$ bir halka ve $N$ bir sol $R$-modül olsun. $r \otimes n \mapsto rn$ dönüşümü, tersi $n \mapsto 1 \otimes n$ olan bir $R \otimes_R N \cong N$ sol $R$-modül izomorfizmasıdır. Aynı yolla, bir sağ $R$-modül $M$ için $M \otimes_R R \cong M$ olur.
:::

::: proof
$(r, n) \mapsto rn$ dengeli dönüşümü (@ex:tnsm-balanced örneğindeki 1. madde), $\varphi(r \otimes n) = rn$ koşulunu sağlayan $\varphi$'yi verir. $\varphi$ $R$-doğrusaldır (@prop:tnsm-bimodule), çünkü $\varphi(s(r \otimes n)) = (sr)n = s\varphi(r \otimes n)$. $\psi(n) = 1 \otimes n$ ile $\varphi\psi(n) = n$ ve $\psi\varphi(r \otimes n) = 1 \otimes rn = r \otimes n$ olur. Demek ki $\psi\varphi$ saf tensörler üzerinde, dolayısıyla her yerde birim dönüşümdür. $M \otimes_R R$ durumu aynıdır.
:::

::: lean prop:tnsm-unit
:::

::: check chk:tnsm-construction
1. $\mathbb{Z}/2 \otimes \mathbb{Z}/2$ için $F$ serbest grubunda $[1, 0]$'ı, $K$'nin üreteçlerinin tam sayı katsayılı bir birleşimi olarak yazın.
2. @eq:tnsm-relations bağıntılarından $(-m) \otimes (-n) = m \otimes n$ olduğunu gösterin.
3. $\mathbb{Z}/3 \otimes \mathbb{Z}/5$ içindeki her saf tensörün $0$ olduğunu gösterin.
4. @prop:tnsm-unit içindeki $\mathbb{Z} \otimes_{\mathbb{Z}} \mathbb{Z}/6 \cong \mathbb{Z}/6$ izomorfizması altında $4 \otimes 5$'in görüntüsünü bulun.
:::
