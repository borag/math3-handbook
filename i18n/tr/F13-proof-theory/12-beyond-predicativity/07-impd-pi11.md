---
title: "Bütün kümeler üzerinde kavrama"
source: content/F13-proof-theory/12-beyond-predicativity/07-impd-pi11.md
source_hash: "c68b4010"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{ID}_1$'de en küçük sabit noktalar yeni işaretler olarak vardır. İkinci mertebeden aritmetikte bunlar *tanımlanabilir*. Bu kısım iki bakışı birbirine bağlar ve bir adım daha ileri, $\Pi^1_1\text{-}\mathsf{CA}_0$'a (@def:soar-pi-one-one) gider. İlk adım dışında sonuçları literatürden alınmıştır ve burada ispatlanmaz.

## Bir tanım ve birçok tanım

$A(P, x)$ pozitif bir formül olsun. @eq:impd-outside içindeki dışarıdan bakış şu formüldür:
$$ \forall Z \, \bigl( \forall y \, ( A(Z, y) \rightarrow y \in Z ) \rightarrow x \in Z \bigr) . $$ {#eq:impd-pi11-fixed}
Bu bir $\Pi^1_1$ formülüdür. Demek ki **Π¹₁ kavraması** (Π¹₁ comprehension) aksiyomu, bu özelliği taşıyan bütün $x$'lerin $I$ kümesini verir. Bu küme kapalıdır. $A(I, x)$ geçerliyse ve $Z$ kapalı bir kümeyse $I \subseteq Z$'dir, dolayısıyla $A$ pozitif olduğundan $A(Z, x)$ geçerlidir ve $x \in Z$ olur. Ayrıca her kapalı *kümenin* içindedir. Bir $F$ formülü bir küme tanımlıyorsa @eq:impd-id-least şeması $F$ için geçerlidir. Burada bu, $\mathsf{ID}_1$'in bütün formülleri için böyledir: Kümeler üzerinde niceleyicileri yoktur, dolayısıyla $\{ x : F(x) \}$ aritmetiksel kavramayla vardır.

[[pi11-comprehension|Π¹₁ kavramasının]] parametresiz bir kullanımı bir tümevarımsal tanım verir. Gerçekten, yalnızca parametresiz $\Pi^1_1$ formülleri için kavraması olan teori, $I_A$ kümeleri hakkında $\mathsf{ID}_1$'den fazlasını ispatlamaz [@freund2022, Teorem 4.5]. Parametrelerle ileri gidebiliriz. $I$ kümesi bir sonraki $A_2(P, x)$ formülünde, onun sabit noktası da $A_3$'te geçebilir. Her $n$ sayısı için, her biri kendisinden önceki kümeleri kullanabilen $n$ tanımın bir $\mathsf{ID}_n$ teorisini elde ederiz. $\mathsf{ID}_{< \omega}$ bunların hepsinin birlikte oluşturduğu teori olsun.

::: theorem thm:impd-pi11 (Π¹₁-CA₀'ın ordinali) {lean="none: stated without proof"}
$\Pi^1_1\text{-}\mathsf{CA}_0$ ile $\mathsf{ID}_{< \omega}$'nın ispat teorisi ordinali aynıdır: $\psi_0(\Omega_\omega)$.
:::

Bu, derleme makalesindeki Teorem 5.13'ün bir parçasıdır [@rathjensieg2024] ve burada ispatlanmaz. Ordinal daha çok ad gerektirir. $\Omega_1 = \Omega$ olsun, $\Omega_{n + 1}$, kardinalitesi $\Omega_n$'ninkinden büyük olan ilk ordinal olsun ve $\Omega_\omega$ bunların limiti olsun. Kurallarda artık bütün bu ordinaller işaret olarak ve her $\Omega_n$ için, değerleri onun altında olan bir çökertme fonksiyonu vardır. $\Omega_1$ için olan fonksiyon $\psi_0$'dır; derleme makalesi $\psi_{\Omega_1}$ yazar. @sec:impd-upper kısmında gördüğümüz gibi, $\alpha = \varepsilon_{\Omega + 1}$'e kadar bu bizim $\psi$'mizdir. Tek bir $\Omega$ işaretiyle yazılan bütün adlar orada biter, ama $\Omega_2$ daha büyüktür ve tırmanış sürebilir.

## Boşluklu ağaçlar

Sonlu nesneler hakkında, $\Pi^1_1\text{-}\mathsf{CA}_0$'ın ispatlamadığı bir teorem var mıdır? $\mathsf{ATR}_0$ için bu, Kruskal teoremiydi (@sec:pdic-kruskal). H. Friedman daha güçlüsünü buldu. Ağaçların şimdi etiketleri vardır ve bir gömme, atladığı düğümlerde de bunları gözetmelidir.

$N \ge 1$ olsun. Düğümlerinin etiketleri $\{ 0, \dots, N - 1 \}$'den olan köklü sonlu ağaçlar alırız. Bir düğümün çocuklarının sırası yoktur. $S \trianglelefteq T$ *boşluklu gömülebilirliği* özyinelemeyle tanımlanır [@freund2022, Tanım 2.2]. İki durumda geçerlidir:

1. köklerin etiketi aynıdır ve $S$'nin çocuk alt ağaçları, her $S_i$ ve onun $T_j$ görüntüsü için $S_i \trianglelefteq T_j$ olacak biçimde, $T$'nin *farklı* çocuk alt ağaçlarına gönderilebilir;
2. $S$'nin kökünün etiketi en çok $T$'nin kökünün etiketi kadardır ve $T$'nin bir $T_i$ çocuk alt ağacı için $S \trianglelefteq T_i$'dir.

$N = 1$ için bu, @lem:pdic-embedding-children lemmasıdır. Genel olarak durum 2, $T$'nin, yolda geçtiğimiz her düğümü için bir koşul koyar. O düğümün etiketi, hâlâ yerleştirmemiz gereken düğümün etiketinden küçük olmamalıdır.

::: example ex:impd-gap (Çok alçak bir boşluk)
$S$, kökten başlayarak etiketleri 1, 1 olan yol olsun ve $T$, etiketleri 1, 0, 1 olan yol olsun. Yalnızca eşit etiketler istersek $S$ gömülebilirdir: kök köke, yaprak yaprağa. Ama $S \trianglelefteq T$ yanlıştır. Durum 1'de, tek bir 1 düğümü olan ağacın 0, 1 yoluna girmesi gerekirdi. Köklerin etiketleri farklıdır ve durum 2'de $1 \le 0$ gerekirdi. $S$'nin kendisi için durum 2'de, $S$'nin 0, 1 yoluna girmesi gerekirdi ve bu da aynı biçimde olmaz.

$T$'nin ortadaki etiketi 1 ise $S \trianglelefteq T$ geçerlidir.
:::

*Boşluklu teorem* şunu söyler: Her $N$ için bu ağaçlar, $\trianglelefteq$ ile, bir iyi ön sıralamadır. Demek ki ağaçların her sonsuz dizisinde $T_i \trianglelefteq T_j$ olan $i < j$ vardır. Teorem Friedman'a aittir ve bir ispatı [@freund2022, Teorem 2.6] içindedir. Şu üç olgu burada ispatlanmaz.

- Tek tek her $N$ için $\Pi^1_1\text{-}\mathsf{CA}_0$, $N$ için teoremi ispatlar [@freund2022, Açıklama 2.7].
- Teoremi bütün $N$'ler için birden ispatlamaz. Bu, Friedman'ın bir sonucudur [@freund2022, Açıklama 2.7]. Onu Simpson yazıya dökmüştür [@simpson1985].
- Yalnızca *parametresiz* $\Pi^1_1$ formülleri için kavramayla, $N = 2$ bile fazladır [@freund2022, Sonuç 7.4]. Nedeni bu bölümün ordinalidir: @sec:impd-notation kısmındaki gösterimler, Freund'un biçimiyle, etiketleri 0 ve 1 olan ağaçlar olarak yazılabilir.

Aynı sınır, N. Robertson ile P. Seymour'un bir teoremi için de geçerlidir: Sonlu çizgelerin her sonsuz dizisinde, $G_i$, $G_j$'nin bir minörü olacak biçimde $i < j$ vardır; yani $G_i$, $G_j$'den düğüm ve ayrıt silerek ve ayrıt daraltarak elde edilir. Friedman, Robertson ve Seymour, $\Pi^1_1\text{-}\mathsf{CA}_0$'ın onu ispatlamadığını gösterdi [@friedmanrobertsonseymour1987]. Bu da burada ispatlanmaz [@freund2022, Açıklama 2.7].

::: check chk:impd-pi11

1. @eq:impd-pi11-fixed için verilen argümanın hangi adımında $A$'nın pozitif olduğunu kullandık?
2. $S$, etiketleri 0, 1 olan yol ve $T$, etiketleri 0, 1, 0, 1 olan yol olsun. $S \trianglelefteq T$ midir? $T$'nin yerinde 0, 0, 1 yolu olsa öyle midir?
3. “Teori her $N$ için, $N$ için teoremi ispatlar, ama teoremi bütün $N$'ler için ispatlamaz.” Bu neden bir çelişki değildir?
:::
