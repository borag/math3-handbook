---
title: Alıştırmalar
source: content/A15-finite-group-theory/11-cfsg-classification/exercises.md
source_hash: "e28e985d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cfsg-below-1000 {level=1}
Mertebesi 1000'den küçük olan, değişmeli olmayan basit grupları Kısım 11.1 ve 11.2'deki tablolarla listeleyin. Sonucu @eq:tnsf-survivors içindeki 21 sayıyla karşılaştırın. Sınıflandırma, Bölüm 4'ün eleğine ne ekler?
:::

::: exercise exr:cfsg-alternating-names {level=1}
$n \ge 5$ olan hangi $A_n$ alterne grupları aynı zamanda Lie tipi gruptur? $A_7$'nin olmadığını mertebeyle gösterin.
:::

::: exercise exr:cfsg-m24-order {level=1}
$M_{24}$'te verilen beş noktayı sabit bırakan alt grubun 48 elemanı vardır. $M_{24}$'ün kaç elemanı $1, 2, 3, 4, 5$ noktalarını, verilen beş farklı noktaya bu sırayla gönderir? Buradan $|M_{24}|$'ü hesaplayın.
:::

::: exercise exr:cfsg-an-involution {level=1}
$n \ge 5$ ve $z = (1\ 2)(3\ 4) \in A_n$ olsun. $z$'nin $A_n$'deki eşleniklerinin sayısını ve $C_{A_n}(z)$'nin mertebesini bulun. En küçük mertebeyi hangi $n$'ler verir?
:::

::: exercise exr:cfsg-psl2-centralizer {level=2}
$q \ge 4$ olmak üzere $G = \mathrm{PSL}_2(q)$ ve $u \in G$ bir involüsyon olsun. $C_G(u)$'nun şöyle olduğunu gösterin:

1. $q$ çift sayı ise mertebesi $q$ olan elemanter değişmeli grup;
2. $q \equiv 1 \pmod 4$ ise mertebesi $q - 1$ olan dihedral grup;
3. $q \equiv 3 \pmod 4$ ise mertebesi $q + 1$ olan dihedral grup.

Burada mertebesi 4 olan dihedral grup $V_4$'tür.
:::

::: exercise exr:cfsg-dihedral {level=2}
$u \ne v$ sonlu bir grupta involüsyonlar ve $n$, $uv$'nin mertebesi olsun. $\langle u, v \rangle$'nin $2n$ elemanı olduğunu ve dihedral olduğunu gösterin. $n = 2$ için bu $V_4$'tür. $u$ ve $v$, $\langle u, v \rangle$'de ne zaman eşleniktir?
:::

::: exercise exr:cfsg-centralizer-two {level=2}
Değişmeli olmayan hiçbir sonlu basit grubun, $|C_G(u)| = 2$ olan bir $u$ involüsyonu olmadığını gösterin. $u$'yu içeren bir Sylow 2-alt grubuyla ikinci bir ispat verin.
:::

::: exercise exr:cfsg-m11-involutions {level=2}
Yalnızca $M_{11}$'in basit olduğunu ve 11 nokta üzerinde kesin 4 kat geçişli olduğunu kullanın.

1. Dört farklı $a, b, c, d$ noktası için $M_{11}$'in tam olarak bir elemanında $(a\ b)$ ve $(c\ d)$ devirlerinin bulunduğunu ve bu elemanın bir involüsyon olduğunu gösterin.
2. Her involüsyonun, uzunluğu 2 olan tam olarak dört devri olduğunu gösterin.
3. 165 involüsyon olduğu, bunların eşlenik olduğu ve her biri için $|C(u)| = 48$ olduğu sonucunu çıkarın.
:::

::: exercise exr:cfsg-m11-twice {level=2}
12 noktanın şu permütasyonlarını ele alın:
$$
a = (1\ 2\ \dots\ 11), \quad b = (3\ 7\ 11\ 8)(4\ 10\ 5\ 6), \quad b' = (1\ 12)(2\ 9)(3\ 10\ 11\ 6)(4\ 7\ 5\ 8)
$$ {#eq:cfsg-two-eleven}
Bir program, $\langle a, b, b' \rangle$'nün 95 040 elemanı olduğunu bulur. $\langle a, b \rangle$ ve $\langle a, b' \rangle$ gruplarının her birinin 7920 elemanı vardır. Noktaların adları değiştirildikten sonra üç permütasyon bizim $M_{12}$ grubumuzdadır. $D$, 24 noktanın, $(a, a^{-1})$ ve $(b, b')$ ikililerinin ürettiği permütasyon grubu olsun. Bir ikilide birinci bileşen ilk 12 nokta üzerinde, ikincisi öbürleri üzerinde etki eder. Bunun da 7920 elemanı vardır.

1. $\langle a, b \rangle$'nin $M_{12}$'de bir nokta sabitleyeni, dolayısıyla $M_{11}$ olduğunu gösterin.
2. $\langle a, b' \rangle$'nün $M_{11}$'e izomorf olduğunu ve $M_{12}$'de $\langle a, b \rangle$ ile eşlenik olmadığını gösterin.
:::

::: exercise exr:cfsg-m22-pairs {level=2}
$H$, $M_{24}$'ün, iki noktalı bir kümeyi kendisine götüren alt grubu olsun. $H$'nin indeksi 2 olan bir $M_{22}$ alt grubu olduğunu gösterin. $|H|$'yi ve $H$'nin $M_{24}$'teki indeksini bulun.
:::

::: exercise exr:cfsg-four-three {level=2}
Kısım 6.8'deki tek mertebeli gruplar teoremini varsayın. Değişmeli olmayan sonlu bir basit grubun mertebesinin 4'e ve en az üç farklı asala bölündüğünü gösterin. A8'in ve Bölüm 4'ün hangi sonuçlarını kullanıyorsunuz?
:::

::: exercise exr:cfsg-solvable-maximal {level=2}
$M$, sonlu bir $G$ grubunun çözülebilir bir maksimal alt grubu olsun. $G$ çözülebilir olmak zorunda mıdır? @thm:cfsg-two-generated ile karşılaştırın.
:::

::: exercise exr:cfsg-agl-no-extension {level=3}
$\mathrm{AGL}_3(2)$ grubu $\mathbb{F}_2^3$'ün 8 vektörü üzerinde 3 kat geçişli olarak etki eder ve üç vektörün sabitleyeninin mertebesi 4'tür. $G$'nin onun 9 nokta üzerinde bir geçişli genişlemesi olduğunu varsayın.

1. $\mathrm{AGL}_3(2)$'nin verilen üç vektörü sabit bırakan alt grubunun tam olarak dört vektörü sabit bıraktığını gösterin.
2. $G$'nin verilen dört noktayı sabit bırakan alt grubunun tam olarak beş noktayı sabit bıraktığını gösterin. Beş noktalı bu kümelerin, dört noktalı her kümeyi tam olarak bir kez içerdiği sonucunu çıkarın.
3. Beş noktalı kümeleri sayın ve bir çelişki bulun.
:::

::: exercise exr:cfsg-m11-twelve {level=3}
$H = \langle a, b' \rangle$, @exr:cfsg-m11-twice alıştırmasındaki ikinci grup olsun. Bir sabitleyen zincirinin yörünge uzunlukları $12, 11, 10$ ve $6$'dır. 12 noktasının $S$ sabitleyenini $a$ ve $v = (2\ 4)(3\ 9)(5\ 10)(7\ 11)$ üretir.

1. $H$'nin 3 kat geçişli olduğunu ve $|S| = 660$ olduğunu gösterin.
2. $S$'nin basit olduğunu sınıflandırmayı kullanmadan gösterin. Sylow 11-alt gruplarını sayın.
3. $a'$ ve $v'$, $\mathbb{F}_{11}$ üzerindeki projektif doğrunun $y \mapsto y + 1$ ve $y \mapsto -3/y$ dönüşümleri olsun. Bir programa göre $(a, a')$ ve $(v, v')$ ikilileri mertebesi 660 olan bir grup üretir. $S \cong \mathrm{PSL}_2(11)$ sonucunu çıkarın.
4. @prop:prim-simple-stabilizer önermesinden $H$'nin basit olduğu sonucunu çıkarın.
:::

::: exercise exr:cfsg-blocks {level=3}
Kısım 11.3'ün gösterimiyle $B = \{0, 1, -1, \infty_1, \infty_2, \infty_3\}$ olsun. $B$'nin $M_{12}$ altındaki görüntülerine *blok* denir.

1. $M_{12}$'nin $B$'yi kendisine götüren elemanlarının, $B$'nin $6!$ permütasyonunun hepsini verdiğini gösterin. $h_1, h_2, h_3$, $y \mapsto -y$ ve $y \mapsto y + 1$ elemanları yeter.
2. 132 blok olduğunu gösterin.
3. Beş noktalı her kümenin tam olarak bir blokta bulunduğunu gösterin.
:::

::: exercise exr:cfsg-small-index {level=3}
$G$, bir $u$ involüsyonu olan, değişmeli olmayan sonlu bir basit grup ve $m = |C_G(u)|$ olsun. @thm:cfsg-brauer-fowler gereğince indeksi $m^2$'den küçük olan bir has alt grup vardır. Bunu iyileştirin: $G$'nin indeksi $m(m + 1)/2$'den küçük olan bir has alt grubu olduğunu gösterin. $x \in G$ için $gxg^{-1} \in \{x, x^{-1}\}$ olan $g$ elemanlarının alt grubunu kullanın. İki sınır $A_5$ için ne söyler?
:::

::: exercise exr:cfsg-orders-computed {level=4 compute=true}
Mertebesi $10^8$'den küçük olan, değişmeli olmayan bütün basit grupları listeleyen bir program yazın. @thm:cfsg-classification teoremini kullanın. Kaç grup, kaç mertebe vardır? Hangi mertebeler iki gruba aittir? Grupların kaçı $\mathrm{PSL}_2(q)$ biçiminde değildir?
:::

::: exercise exr:cfsg-lean-dihedral {level=2 lean=true}
Mertebesi 2 olan iki elemanın bir dihedral grup ürettiğini Lean'de Mathlib ile ispatlayın. Bunu her grup için ifade edin. Mathlib'de `DihedralGroup 0` sonsuz dihedral gruptur ve `orderOf`, mertebesi sonsuz olan bir eleman için 0'dır.
:::

## Konuşalım

- 15 000 sayfalık bir ispat bir ispat mıdır? Sizi hangisi daha çok ikna ederdi: tek bir dizi hâlinde ikinci bir ispat mı, yoksa bir bilgisayarın yaptığı bir kontrol mü?
- Bir makale sınıflandırmayı bir tek lemma için kullanıyor. Girişi ne söylemelidir?
- Sporadik gruplar tablosunun hangi parçasını bir programla kontrol edebilirdiniz, hangi parçasını edemezdiniz?
