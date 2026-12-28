---
title: İki grup ne zaman aynıdır
source: content/A3-groups/01-symmetries/07-grp-isomorphic.md
source_hash: "35eff82e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

4 modülünde tam sayıların toplama altındaki grubu ile 5 modülündeki tersinir elemanların çarpma altındaki grubu farklı görünür. Biri $+$, öbürü $\times$ kullanır ve elemanları farklı sayılardır. Yine de tabloları aynı örüntüye sahiptir. Bu kısım “aynı örüntü”yü kesin hâle getirir ve iki grubun aynı olmadığını gösteren testler verir.

## Bir tabloyu yeniden adlandırmak

$\mathbb{Z}/4$ grubunu $0, 1, 2, 3$ diye, $U(5)$ grubunu $1, 2, 4, 3$ diye sıralayın. Bunlar 5 modülünde $2^0, 2^1, 2^2, 2^3$ kuvvetleridir. Şimdi $\mathbb{Z}/4$ içindeki her $k$ elemanını $2^k \bmod 5$ olarak yeniden adlandırın. $1 + 2 = 3$ toplamı $2 \cdot 4 = 8 = 3$ çarpımına, $3 + 3 = 2$ toplamı $3 \cdot 3 = 9 = 4$ çarpımına dönüşür. @fig:grp-same-tables içindeki resim 16 elemanın hepsini kontrol eder: yeniden adlandırmadan sonra birinci tablo ikinci tablodur.

::: figure fig:grp-same-tables {fig=a3-grp-same-tables width=0.75}
$\mathbb{Z}/4$ grubunun toplama altındaki tablosu ve $U(5)$ grubunun çarpma altındaki tablosu. $U(5)$ elemanları $1, 2, 4, 3$ diye sıralanmıştır. Bir hücrenin rengi, içindeki elemanın listedeki yerinin rengidir. İki tabloda aynı hücreler aynı renktedir.
:::

Yeniden adlandırma işe yarar, çünkü $2^{a+b} = 2^a 2^b$ olur ve 5 modülünde $2^4 = 16 = 1$ olduğu için üsler 4 modülünde sayılır. Bu türden bir yeniden adlandırma, bir sonraki tanımın fikridir.

::: definition def:grp-isomorphism (Grup izomorfizması)
$G$ ve $H$ birer grup olsun. Birebir örten bir $\varphi \colon G \to H$ fonksiyonu şu koşulu sağlıyorsa ona $G$'den $H$'ye bir **izomorfizma** (isomorphism) denir:
$$ \varphi(ab) = \varphi(a)\,\varphi(b) \quad \text{şu değerlerin her biri için: } a, b \in G . $$ {#eq:grp-hom-rule}
$G$'den $H$'ye bir izomorfizma varsa bu gruplar izomorftur ve $G \cong H$ yazılır.
:::

::: lean def:grp-isomorphism
:::

Soldaki $ab$ çarpımı $G$ içinde, sağdaki çarpım $H$ içinde alınır. Bir grup $+$ ile yazılmışsa kural o tarafta $+$ ile okunur: yukarıdaki $\varphi(k) = 2^k$ için $\varphi(a + b) = \varphi(a)\varphi(b)$ olur. Tablolar açısından $\varphi$, $a$ satırı ile $b$ sütunundaki elemanı, $\varphi(a)$ satırı ile $\varphi(b)$ sütunundaki elemana götürür. Demek ki bir izomorfizma, elemanların bir yeniden adlandırılmasıdır ve bir [[cayley-table|Cayley tablosu]]nu ötekine çevirir.

İki örnek daha. $0 \mapsto 1$ ve $1 \mapsto -1$ ile verilen $\mathbb{Z}/2 \to \{1, -1\}$ dönüşümü, çarpma altındaki $\{1, -1\}$ grubuna bir izomorfizmadır: $1 + 1 = 0$ işlemi $(-1)(-1) = 1$ işlemine gider. Üstel fonksiyon $x \mapsto e^x$, $\mathbb{R}$'den pozitif gerçek sayılara birebir örten bir fonksiyondur ve $e^{a+b} = e^a e^b$ olur. Yani toplama altında gerçek sayılar ile çarpma altında pozitif gerçek sayılar izomorftur ve logaritma ters izomorfizmadır. Logaritma tabloları, üç yüzyıl boyunca bu izomorfizma sayesinde çarpımları toplamlara çevirdi.

## Bir izomorfizma neyi korur

::: proposition prop:grp-isomorphism-basics (Birim, tersler ve kuvvetler)
$\varphi \colon G \to H$ bir izomorfizma olsun. O zaman her $g \in G$ ve her $n$ tam sayısı için $\varphi(e_G) = e_H$, $\varphi(g^{-1}) = \varphi(g)^{-1}$ ve $\varphi(g^n) = \varphi(g)^n$ olur. Ters dönüşüm $\varphi^{-1} \colon H \to G$ de bir izomorfizmadır.
:::

::: proof
$e_G e_G = e_G$ eşitliğinden $\varphi(e_G)\varphi(e_G) = \varphi(e_G)$ elde ederiz ve sadeleştirme (@prop:grp-cancellation) $\varphi(e_G) = e_H$ verir. Sonra $\varphi(g)\varphi(g^{-1}) = \varphi(g g^{-1}) = e_H$ olur, yani $\varphi(g^{-1})$, $\varphi(g)$'nin tersidir. $n \geq 0$ için kuvvet kuralı @eq:grp-hom-rule eşitliğinden tümevarımla çıkar. $n < 0$ için kuralı $g^{-1}$'e uygulayın.

Ters dönüşüm $\varphi^{-1}$ birebir örtendir (@thm:bijective-iff-inverse). $H$ içinde $x$ ve $y$ alın, $a = \varphi^{-1}(x)$ ve $b = \varphi^{-1}(y)$ olsun. O zaman $\varphi(ab) = xy$ olur, dolayısıyla $\varphi^{-1}(xy) = ab = \varphi^{-1}(x)\varphi^{-1}(y)$.
:::

::: lean prop:grp-isomorphism-basics
:::

İzomorfizma eşitlik gibi davranır. Her grup, birim fonksiyonla kendisine izomorftur. $G \cong H$ ise önermeye göre $H \cong G$ olur. $\varphi \colon G \to H$ ve $\psi \colon H \to K$ izomorfizmalar ise $\psi \circ \varphi$ birebir örtendir (@cor:fun-comp-bijective) ve $\psi(\varphi(ab)) = \psi(\varphi(a))\,\psi(\varphi(b))$ olur. Böylece $\cong$, herhangi bir grup kümesi üzerinde bir [[equivalence-relation|denklik bağıntısı]]nın üç özelliğine sahiptir.

::: proposition prop:grp-isomorphism-invariants (İzomorfizmanın değişmezleri)
$G \cong H$ olsun. O zaman:

1. $|G| = |H|$;
2. ancak ve ancak $H$ değişmeli ise $G$ değişmelidir;
3. her $n \geq 1$ için $G$'nin ve $H$'nin mertebesi $n$ olan elemanlarının sayısı aynıdır.
:::

::: proof
Bir $\varphi$ izomorfizması birebir örtendir, bu birinci iddiayı verir. $G$ değişmeli ise $H$ içinde $x = \varphi(a)$ ve $y = \varphi(b)$ alın. O zaman $xy = \varphi(ab) = \varphi(ba) = yx$ olur. Aynı akıl yürütme $\varphi^{-1}$ ile karşıtını verir. Üçüncü iddia için: $\varphi$ birebir olduğundan ve $e_G$'yi $e_H$'ye götürdüğünden, ancak ve ancak $\varphi(g)^k = \varphi(g^k) = e_H$ ise $g^k = e_G$ olur. Böylece $g$ ile $\varphi(g)$'nin mertebesi aynıdır ve $\varphi$, $G$ içindeki mertebesi $n$ olan elemanları $H$ içindeki mertebesi $n$ olan elemanlara örten biçimde götürür.
:::

::: lean prop:grp-isomorphism-invariants
:::

Değişmezler “bu gruplar farklı mı?” sorusunu yanıtlar. $\mathbb{Z}/6$ ve $S_3$ gruplarının ikisinin de altı elemanı vardır ama $\mathbb{Z}/6$ değişmeli, $S_3$ değişmeli değildir, bu yüzden izomorf değildirler. $\mathbb{Z}/4$ ve $U(8)$ gruplarının ikisi de 4 mertebeli değişmeli gruplardır. Ama $\mathbb{Z}/4$ içinde $1$'in mertebesi 4'tür, $U(8)$ içinde ise $1$ dışındaki her elemanın mertebesi 2'dir. Yani $U(8) \not\cong \mathbb{Z}/4$ olur ve Klein dörtlü grubu mertebesi 4 olan ikinci bir gruptur.

::: pitfall pit:grp-invariants-not-enough
Üç değişmez, izomorf olmayan gruplar için de aynı çıkabilir. En küçük örnekler 16 mertebelidir. Yani değişmezler iki grubun farklı olduğunu ispatlar ama iki grubun aynı olduğunu ispatlamaz. Bunun için bir izomorfizmaya ihtiyacınız vardır.
:::

## Bir izomorfizma bulmak

$G \cong H$ olduğunu ispatlamak için birebir örten bir fonksiyon yazın ve @eq:grp-hom-rule koşulunu kontrol edin. Üreteçlerle verilen gruplarda kontrol kısadır. Sonraki örnek bunu üçgen için gösterir.

::: example ex:grp-d3-s3 (Üçgen grubu $S_3$'tür)
Üçgenin her simetrisini, 1, 2, 3 yerlerinde yaptığı permütasyona gönderin. $r$ dönmesi $(1\ 2\ 3)$'e, 1 numaralı yerden geçen eksene göre $s$ yansıması $(2\ 3)$'e gider. Bir simetri, bir doğru üzerinde olmayan üç köşeye ne yaptığıyla belirlenir (@lem:grp-three-points). Yani farklı simetriler farklı permütasyonlar verir ve dönüşüm birebirdir. İki grubun da altı elemanı vardır, bu yüzden dönüşüm birebir örtendir. Çarpım kuralı geçerlidir, çünkü hareketleri bileştirmek, bunların yerler üzerindeki etkisini bileştirir. Dolayısıyla $D_3 \cong S_3$ olur. $n \geq 4$ için aynı dönüşüm birebirdir ama örten değildir, çünkü $2n < n!$.
:::

Aynı biçimde @sec:grp-permutations, $GL_n$ içinde $S_n$'nin bir kopyasını vermişti: $\sigma \mapsto M_\sigma$ dönüşümü $M_\sigma M_\tau = M_{\sigma\tau}$ eşitliğini sağlar ve $S_n$'den permütasyon matrislerinin grubuna bir izomorfizmadır.

İzomorfizma farkıyla mertebesi 4 olan kaç grup vardır? @exr:grp-cayley-1854 alıştırması iki tane olduğunu gösterir: $\mathbb{Z}/4$ ve Klein dörtlü grubu. Mertebesi 6 olan da iki grup vardır: $\mathbb{Z}/6$ ve $S_3$. Arthur Cayley her iki sayıyı da 1854'te buldu. Bölüm 12 listeyi 15'e kadar bütün mertebelere genişletir.

::: check chk:grp-isomorphic
1. $\mathbb{Z}/2$'den, eşkenar olmayan bir ikizkenar üçgenin $e$ ve $s$ simetrilerinden oluşan gruba bir izomorfizma yazın.
2. $\mathbb{Z}/6$ ve $U(7)$ izomorf mudur? $U(7)$ içinde $3$'ün mertebesini bulun.
3. $\mathbb{Z}/8$, $D_4$'e izomorf mudur? $D_4$, $U(15)$'e izomorf mudur?
:::
