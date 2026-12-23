---
title: "Sınıflandırma teoremi"
source: content/A9-lie-algebras/09-dynkin-classification/08-dynk-classification.md
source_hash: "6a9ff8f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bütün parçalar elimizde: diyagramların listesi, her biri için bir kök sistemi ve bir kök sisteminden bir cebire giden yol.

## İstisnai cebirler

::: definition def:dynk-exceptional (İstisnai Lie cebiri)
$\mathbb{C}$ üzerinde, kök sisteminin tipi $E_6$, $E_7$, $E_8$, $F_4$ ya da $G_2$ olan sonlu boyutlu basit bir Lie cebirine **istisnai Lie cebiri** (exceptional Lie algebra) denir. Bu tipler için, $C$ Cartan matrisinin $L(C)$ cebirini $\mathfrak{e}_6$, $\mathfrak{e}_7$, $\mathfrak{e}_8$, $\mathfrak{f}_4$ ve $\mathfrak{g}_2$ ile gösteririz.
:::

::: lean def:dynk-exceptional
:::

@thm:dynk-serre gereğince beş $L(C)$ cebiri yarı basittir ve kök sistemleri verilen indirgenemez kök sistemidir. @thm:rsys-simple-irreducible gereğince basittirler. Demek ki istisnai Lie cebirleri vardır ve bu kitapta varlıkları Serre teoremine dayanır.

## Teorem

Sonraki teorem, $\mathbb{C}$ üzerindeki **basit Lie cebirlerinin sınıflandırılması**dır (classification of simple Lie algebras). Bu, cildin dönüm noktasıdır.

::: theorem thm:dynk-classification (Basit Lie cebirlerinin sınıflandırılması) {lean="none: Mathlib has no classification of the simple Lie algebras over ℂ"}
$\mathbb{C}$ üzerindeki sonlu boyutlu her basit Lie cebiri, aşağıdaki listenin tek bir cebirine izomorftur.

- $n \geq 1$ olan $\mathfrak{sl}_{n+1}$, tipi $A_n$;
- $n \geq 2$ olan $\mathfrak{so}_{2n+1}$, tipi $B_n$;
- $n \geq 3$ olan $\mathfrak{sp}_{2n}$, tipi $C_n$;
- $n \geq 4$ olan $\mathfrak{so}_{2n}$, tipi $D_n$;
- boyutları $14$, $52$, $78$, $133$ ve $248$ olan beş cebir: $\mathfrak{g}_2$, $\mathfrak{f}_4$, $\mathfrak{e}_6$, $\mathfrak{e}_7$ ve $\mathfrak{e}_8$.

Rankı $\ell$ olan ve $N$ pozitif kökü bulunan bir cebirin boyutu $\ell + 2N$'dir.
:::

::: proof
*Bir cebirin tipi.* $L$ basit olsun. Maksimal bir $H$ toral alt cebiri seçin. $L$'nin $H$'ye göre $\Phi$ kök sistemi, @thm:rsys-simple-irreducible gereğince indirgenemezdir. @thm:dynk-root-systems gereğince, hangi tabanı kullanırsak kullanalım, dokuz tipten tek birindedir.

*Tip $H$'ye bağlı değildir.* $f \colon L \to L'$, basit Lie cebirlerinin bir izomorfizması olsun. $H'$, $L'$'nün, kök sistemi $\Phi'$ olan herhangi bir maksimal toral alt cebiri olsun. $L' = L$ ve $f = \mathrm{id}$ durumu da buna dahildir. $f(H)$ görüntüsü $L'$'nün maksimal bir toral alt cebiridir. @prop:rtsp-toral-cartan gereğince $f(H)$ ve $H'$, $L'$'nün Cartan alt cebirleridir. @thm:rtsp-conjugacy gereğince $L'$'nün, $g(f(H)) = H'$ olan bir $g$ otomorfizması vardır. $a = g \circ f$ koyalım. O zaman $a \colon L \to L'$, $a(H) = H'$ olan bir izomorfizmadır.

Bir $\beta \in \Phi$ kökü ve $x \in L_\beta$, $h' \in H'$ için $[h', a(x)] = a([a^{-1}(h'), x]) = \beta(a^{-1}(h'))a(x)$'tir. Demek ki $\beta \mapsto \beta \circ a^{-1}$, $\Phi$'den $\Phi'$'ye birebir örten bir dönüşümdür ve bir $H^* \to H'^*$ doğrusal dönüşümünden gelir. $a$ izomorfizması $L$'nin Killing formunu $L'$'nünkine taşır. Köklerin gerçek germeleri üzerindeki iç çarpımlar Killing formlarından gelir, dolayısıyla doğrusal dönüşüm onları korur. Demek ki $\Phi$ ve $\Phi'$ izomorftur. İzomorf cebirlerin, maksimal toral alt cebirlerin bütün seçimleri için, aynı tipte olduğunu görürüz.

*Listede her tipten yalnız bir cebir vardır.* @prop:rtsp-classical-roots ve Kısım 7.9 gereğince dört klasik seri basittir ve kök sistemleri $A_n$, $B_n$, $C_n$ ve $D_n$'dir. $n$ üzerindeki koşullar @thm:dynk-diagrams teoremindeki koşullardır. Öteki beş tip istisnai cebirlere aittir.

*Verilen bir $L$ için varlık ve biriciklik.* $L$, tipi $X$ olan basit bir cebir ve $L'$, listedeki $X$ tipinde cebir olsun. @thm:dynk-root-systems gereğince kök sistemleri izomorftur. Demek ki @thm:dynk-isomorphism gereğince $L \cong L'$'dür. $L$ listedeki $L''$'ye de izomorfsa $L''$'nin tipi de $X$'tir, dolayısıyla $L'' = L'$'dür.

*Boyut.* Kök uzayı ayrışımı $\dim L = \ell + |\Phi| = \ell + 2N$ verir. İstisnai tipler için kök sayıları $12$, $48$, $72$, $126$ ve $240$'tır.
:::

@fig:dynk-dimensions içindeki resim, boyutların rankla nasıl büyüdüğünü gösterir.

::: figure fig:dynk-dimensions {fig=a9-dynk-dimensions width=0.95}
Rankı en çok $8$ olan basit Lie cebirlerinin boyutları. $B_n$ ve $C_n$ serilerinin boyutları eşittir ve ikisi, $n = 2$'de başlayan aynı eğriyi paylaşır. Beş istisnai cebir, boyutlarıyla birlikte renkli çizilmiştir.
:::

## İspat neye dayanır

Bu kitap, ispatsız ifade ettiği iki teorem dışında, sınıflandırmayı ispatlar. Bunların tam olarak nerede kullanıldığını söyleyelim.

- *Serre teoremi* (@thm:dynk-serre) beş istisnai cebirin varlığını verir. İzomorfizma teoremini de verir. Demek ki kök sistemi $A_n$ olan her basit cebirin $\mathfrak{sl}_{n+1}$ olduğu ifadesi için, ve aynı biçimde öteki bütün tipler için, ona ihtiyacımız vardır.
- *Eşleniklik teoremi* (@thm:rtsp-conjugacy) tipin $H$'nin seçimine bağlı olmadığı ifadesini verir. O olmadan her basit cebirin listede olduğunu bilirdik, ama listede tekrar olmadığını bilmezdik.

Geri kalan her şey burada ispatlanmıştır: diyagramların sınıflandırılması, dokuz kök sistemi ve bunların arasındaki eşleme.

Bazı tekrarlar için boyut yeter. $\mathfrak{sl}_9$ ve $\mathfrak{so}_9$ cebirlerinin boyutları $80$ ve $36$'dır. Ama $\mathfrak{so}_{13}$, $\mathfrak{sp}_{12}$ ve $\mathfrak{e}_6$'nın hepsinin boyutu $78$'dir ve $\mathfrak{so}_{2n+1}$ ile $\mathfrak{sp}_{2n}$'nin boyutu her zaman aynıdır. Bunları ayırmak için kök sistemine ihtiyacımız vardır.

İstisnai cebirleri kurmanın başka yolları vardır. En eskisi $\mathfrak{g}_2$ ile ilgilidir. Oktonyonlar, birleşmeli olmayan bir çarpımı olan $8$ boyutlu bir cebirdir. Türetmeleri $14$ boyutlu basit bir Lie cebiri oluşturur ve bu $\mathfrak{g}_2$'dir. Gruplar için karşılık gelen ifade Cartan'ındır ve 1914 tarihlidir [@baez2002]. @exr:dynk-octonions onu ispatlar ve varlık için Serre'in hiçbir teoremini kullanmaz. Öteki istisnai cebirler de oktonyonlarla ilişkilidir [@baez2002].

::: example ex:dynk-semisimple (Yarı basit cebirler)
@thm:kill-simple-ideals gereğince yarı basit bir Lie cebiri basit ideallerin bir direkt toplamıdır ve bu idealler biriciktir. Demek ki teorem yarı basit Lie cebirlerini de sınıflandırır: bunlar, tekrarlara izin verilen, bağlantılı diyagramların sonlu listelerine karşılık gelir. Hangi yarı basit cebirlerin boyutu $16$'dır? Boyutu en çok $16$ olan basit cebirlerin boyutları $3$, $8$, $10$, $14$ ve $15$'tir. $16 = 8 + 8 = 10 + 3 + 3$'tür ve bu sayıların başka hiçbir toplamı $16$ değildir. Demek ki iki cebir vardır: $\mathfrak{sl}_3 \oplus \mathfrak{sl}_3$ ve $\mathfrak{so}_5 \oplus \mathfrak{sl}_2 \oplus \mathfrak{sl}_2$.
:::

## Küçük ranklar

Liste $B_n$'yi $n = 2$'de, $C_n$'yi $n = 3$'te ve $D_n$'yi $n = 4$'te başlatır. Daha öncesinde ne olur?

::: proposition prop:dynk-low-rank (Küçük rankta izomorfizmalar) {lean="none: isomorphisms of classical Lie algebras of small rank; Mathlib does not have them"}
$\mathbb{C}$ üzerinde şunlar geçerlidir:
$$ \mathfrak{so}_3 \cong \mathfrak{sp}_2 = \mathfrak{sl}_2, \qquad \mathfrak{so}_5 \cong \mathfrak{sp}_4, \qquad \mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2, \qquad \mathfrak{so}_6 \cong \mathfrak{sl}_4 . $$
:::

::: proof
Birinci ve üçüncü ifade Bölüm 1'dedir (@prop:lalg-so4). $\mathfrak{so}_5$ ve $\mathfrak{sp}_4$'ün kök sistemleri $B_2$ ve $C_2$'dir. İkisinin de rankı $2$'dir ve $8$ kökü vardır, dolayısıyla @thm:rsys-rank-two gereğince izomorfturlar. @thm:dynk-isomorphism teoremini uygularız.

$\mathfrak{so}_6$'nın kök sistemi, tabanı $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_2 + \varepsilon_3$ olan $D_3$'tür. Birinci kök öteki ikisiyle tekli ayrıtlarla birleştirilmiştir ve bu ikisi birbirine ortogonaldir. Demek ki diyagram üç köşeli bir zincir, yani $A_3$ diyagramıdır. @thm:dynk-cartan-determines ve @thm:dynk-isomorphism gereğince $\mathfrak{so}_6 \cong \mathfrak{sl}_4$'tür.
:::

Demek ki @fig:dynk-low-rank içinde yeni bir durum gibi görünen her diyagram eski bir diyagramdır. İspat açık bir dönüşüm vermez. $\mathfrak{so}_6$ için $\mathbb{C}^4$'ün dış karesi bir tane verir (@exr:dynk-so6). $\mathfrak{so}_2$'nin boyutu $1$'dir ve bu cebir yarı basit değildir.

::: figure fig:dynk-low-rank {fig=a9-dynk-low-rank width=0.95}
Küçük rankta eşit diyagramlar. $B_2$ ve $C_2$ yalnızca numaraların yer değiştirmesiyle ayrılır. $D_2$ ve $A_1 \times A_1$, ayrıtı olmayan iki köşedir. $D_3$ ve $A_3$'te, $D_3$'ün $1$ köşesi zincirin ortasıdır.
:::

::: check chk:dynk-classification
1. Basit bir Lie cebirinin rankı $4$, boyutu $36$'dır. Hangi cebirler mümkündür ve bunların arasında nasıl karar verebilirsiniz?
2. İspatın hangi adımı $\mathbb{R}$ üzerinde geçersiz olurdu?
3. Boyutu $11$ olan bütün yarı basit Lie cebirlerini izomorfizma farkıyla bulun.
:::
