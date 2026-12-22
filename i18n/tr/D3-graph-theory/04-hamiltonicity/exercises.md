---
title: Alıştırmalar
source: content/D3-graph-theory/04-hamiltonicity/exercises.md
source_hash: "e5afe522"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ham-small {level=1}
Şu çizgelerden hangileri Hamilton çizgesidir, hangileri izlenebilirdir: $K_{1,3}$ yıldızı, $K_{2,3}$ tam iki parçalı çizgesi, $n \ge 3$ için $W_n$ tekerleği, $Q_3$ küpü ve beşgen prizma?
:::

::: exercise exr:ham-closure-small {level=1 compute=true}
`examples/D3/hamilton` programlarını kullanın.

1. @fig:ham-closure içindeki çizgeyi, resmi çizen programdaki ayrıt listesiyle kurun ve `Closure` fonksiyonunun $K_7$ döndürdüğünü, `Chvatal` fonksiyonunun yanlış döndürdüğünü kontrol edin.
2. Bu çizgede ve Petersen çizgesinde `HeldKarp` fonksiyonunu çalıştırın.
3. $C_8$ döngüsünde ve $K_{3,5}$ çizgesinde `Toughness` fonksiyonunu çalıştırın ve sonuçları @chk:ham-toughness ve @exr:ham-tough-kmn ile karşılaştırın.
:::

::: exercise exr:ham-tough-kmn {level=1}
$1 \le m \le n$ ve $n \ge 2$ olsun. $t(K_{m,n}) = m/n$ olduğunu gösterin. $K_{m,n}$ hangi $m$ ve $n$ için 1-dayanıklıdır?
:::

::: exercise exr:ham-ore-edges {level=2}
$G$ çizgesinin $n \ge 3$ köşesi ve en az $\binom{n-1}{2} + 2$ ayrıtı olsun. $G$'nin Ore koşulunu sağladığını, dolayısıyla Hamilton çizgesi olduğunu ispatlayın. $\binom{n-1}{2} + 1$ ayrıtlı ve Hamilton çizgesi olmayan bir çizge bulun.
:::

::: exercise exr:ham-kmn {level=2}
$K_{m,n}$ çizgesinin ancak ve ancak $m = n \ge 2$ ise Hamilton çizgesi olduğunu ve ancak ve ancak $\lvert m - n \rvert \le 1$ ise izlenebilir olduğunu ispatlayın.
:::

::: exercise exr:ham-petersen-path {level=2}
Petersen çizgesinde bir Hamilton yolu bulun. Petersen çizgesinin hiçbir Hamilton yolunun uç köşelerinin komşu olmadığını gösterin.
:::

::: exercise exr:ham-herschel {level=2}
$G$, @fig:ham-opening içindeki Herschel çizgesi olsun; parçaları 5 ve 6 köşelidir.

1. $t(G) \le 5/6$ olduğunu gösterin.
2. $G$'nin bir Hamilton yolunun iki ucunun da 6 köşeli parçada bulunduğunu gösterin.
3. Çizge 3-bağlantılıdır ve $\alpha(G) = 6$'dır. @cor:ham-path-chvatal-erdos uygulanır mı?
:::

::: exercise exr:ham-degree-sequences {level=2 compute=true}
Sıralı bir derece listesi alan bir `Chvatal` sürümü yazın. Bunu $2, 2, 2, 2, 2$ ve $2, 3, 3, 3, 3, 4$ ve $1, 3, 3, 3, 4, 4$ ve $2, 2, 3, 4, 4, 5, 5, 5$ dizilerine uygulayın. Testi geçen her dizi için bu derecelere sahip bir çizge kurun ve `HeldKarp` ile bir Hamilton döngüsü bulun. İlk dizinin testi geçememesi $C_5$ hakkında size ne söylüyor?
:::

::: exercise exr:ham-closure-traceable {level=3}
$G$'nin $n \ge 2$ köşesi olsun ve $u, v$, $\deg(u) + \deg(v) \ge n - 1$ koşulunu sağlayan, komşu olmayan iki köşe olsun. $G$'nin ancak ve ancak $G + uv$ izlenebilir ise izlenebilir olduğunu ispatlayın. @prop:ham-traceable önermesini kullanın. Komşu olmayan herhangi iki köşenin derece toplamı en az $n - 1$ ise $G$'nin izlenebilir olduğu sonucunu çıkarın.
:::

::: exercise exr:ham-posa {level=3}
@cor:ham-posa sonucunu @thm:ham-chvatal-degree teoreminden türetin.
:::

::: exercise exr:ham-grinberg-mod3 {level=3}
$G$ bir düzlem çizgesi olsun ve uzunluğu 9 olan bir yüz dışında her yüzünün uzunluğu 5 ya da 8 olsun. $G$'nin Hamilton çizgesi olmadığını ispatlayın. Grinberg, bu türden 44 köşeli, 3-düzenli ve 3-bağlantılı bir düzlemsel çizge kurdu [@grinberg1968].
:::

::: exercise exr:ham-petersen-minus {level=3}
$n \ge 4$ köşeli bir $G$ çizgesi Hamilton çizgesi değilse ve her $v$ köşesi için $G - v$ bir Hamilton çizgesi ise $G$'ye *hipohamiltoniyen* denir.

1. Petersen çizgesinden $u_0$ çıkarıldığında kalan çizgenin bir Hamilton döngüsünü bulun. Petersen çizgesinin $u_0$'ı herhangi bir başka köşeye götüren bir otomorfizması vardır. Çizgenin hipohamiltoniyen olduğu sonucuna varın.
2. Her hipohamiltoniyen çizgenin 3-bağlantılı olduğunu ispatlayın.
:::

::: exercise exr:ham-line-graph {level=3}
$G$'nin en az üç ayrıtı olsun. $G$'nin her ayrıtının bir ucu $T$ üzerindeyse $G$'nin $T$ kapalı patikasına *baskın* denir. $G$'nin baskın bir kapalı patikası varsa Bölüm 3'teki $L(G)$ ayrıt çizgesinin bir Hamilton çizgesi olduğunu ispatlayın.
:::

::: exercise exr:ham-tough-bounds {level=3}
$G$ bağlantılı ve tam olmayan bir çizge olsun. $\kappa(G)/\alpha(G) \le t(G) \le \kappa(G)/2$ olduğunu ispatlayın. İki sınırı da Petersen çizgesinde kontrol edin.
:::

::: exercise exr:ham-bondy-paper {level=4}
Herhangi iki köşesi bir Hamilton yolunun uçları olan çizgeye *Hamilton-bağlantılı* denir. $G$'nin $n \ge 3$ köşesi olsun ve $u, v$, $\deg(u) + \deg(v) \ge n + 1$ koşulunu sağlayan, komşu olmayan iki köşe olsun. $G$'nin ancak ve ancak $G + uv$ Hamilton-bağlantılı ise Hamilton-bağlantılı olduğunu ispatlayın [@bondy1976]. İki $x, y$ köşesi için $x$ ve $y$'ye komşu yeni bir $z$ köşesi ekleyin ve @thm:ham-closure teoremini uygulayın.
:::

::: exercise exr:ham-chvatal-erdos-paper {level=4}
$\kappa(G) \ge \alpha(G) + 1$ olan bir $G$ çizgesinin Hamilton-bağlantılı olduğunu ispatlayın [@chvatal1972]. İki $x, y$ köşesi için $x$'ten $y$'ye en uzun bir $P$ yolunu ve bu yolun dışında bir $w$ köşesini alın; $w$'den $P$'ye giden bir yelpazeyle @thm:ham-chvatal-erdos teoreminin ispatını izleyin.
:::

::: exercise exr:ham-posa-lemma {level=4}
$P = x_0 x_1 \dots x_k$, $G$'nin en uzun bir yolu olsun. $i < k - 1$ için $x_k x_i$ ayrıtındaki bir döndürme $x_0$'ı korur ve yeni uç olarak $x_{i+1}$'i verir. $R$, $P$'den bir döndürme dizisiyle elde edilen yolların uçlarının kümesi olsun. $N(R)$, $R$'nin dışında kalan ve $R$'de komşusu olan köşelerin kümesi olsun. $R^-$, $P$ üzerinde $R$'nin bir köşesinden hemen önce gelen köşelerin kümesi, $R^+$ ise hemen sonra gelenlerin kümesi olsun. Pósa lemmasını ispatlayın: $N(R) \subseteq R^- \cup R^+$ ve dolayısıyla $\lvert N(R) \rvert \le 2 \lvert R \rvert - 1$.
:::
