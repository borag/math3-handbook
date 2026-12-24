---
title: Kitap sonu değerlendirmesi
source: content/G1-topology/99-back/02-g1-milestone-check.md
source_hash: "6989e181"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol, kitabın dönüm noktasını sınar: Tychonoff teoremini ultrafiltrelerle ispatlayabilir ve bunun seçim aksiyomu bakımından neye mal olduğunu söyleyebilirsiniz. Ayrıca bu teoreme götüren ve ondan sonra gelen uzayları ve araçları da sınar. Dört grupta 15 soru vardır, kitabın her kesimi için bir grup. Soruları kurşun kalemle çözün. Çoğu kişi için yaklaşık 90 dakika gerekir. Cevaplar @sec:g1-milestone-answers içindedir ve her cevap yeniden okunacak kısımları belirtir.

## Uzaylar, dönüşümler ve yapılar

1. $X = \{ a, b, c \}$ kümesi üzerinde $\mathcal{T} = \{ \emptyset, \{ a \}, \{ a, b \}, X \}$ bir topoloji midir? $\{ b \}$ kümesinin kapanışını ve $\{ a, c \}$ kümesinin içini bulun.
2. $[a, b)$ aralıklarının $\mathbb{R}$ üzerinde bir topolojinin tabanını oluşturduğunu ve bu topolojinin olağan topolojiden daha ince olduğunu gösterin; bu topolojiyle $\mathbb{R}$'ye Sorgenfrey doğrusu denir. Sorgenfrey doğrusundan kendisine giden $x \mapsto -x$ dönüşümü sürekli midir?
3. $f \colon [0, 1] \to S^1$ dönüşümü $f(t) = (\cos 2 \pi t, \sin 2 \pi t)$ olsun. $f$ dönüşümünün, $[0, 1]$ aralığının $0$ ile $1$'i yapıştıran bölüm uzayından çember üzerine bir homeomorfizma verdiğini gösterin.
4. $\mathbb{R}^{\mathbb{N}}$ içinde $x_n$, bütün koordinatları $1/n$ olan nokta olsun. $(x_n)$ dizisi çarpım topolojisinde $0$'a yakınsar mı? Kutu topolojisinde yakınsar mı?

## Uzayların özellikleri

5. Bağlantılılığı kullanarak $[0, 1)$ ve $(0, 1)$ uzaylarının homeomorf olmadığını gösterin.
6. Kompakt bir uzaydan Hausdorff bir uzaya giden sürekli bir birebir örten dönüşümün homeomorfizma olduğunu gösterin. Kompakt bir uzaydan Hausdorff olmayan bir uzaya giden ve homeomorfizma olmayan sürekli bir birebir örten dönüşüm verin.
7. Ayrık topolojili $\mathbb{N}$ uzayının tek nokta kompaktlaştırmasını betimleyin. $\mathbb{Q}$ uzayının tek nokta kompaktlaştırması neden bir Hausdorff uzayı değildir?
8. Sorgenfrey doğrusu normaldir, Sorgenfrey düzlemi ise normal değildir. Jones lemması, düzlemin hangi iki özelliğini kullanır? Bu örnek, normal uzayların çarpımları hakkında ne söyler?
9. Urysohn lemmasını ifade edin. Bunu kullanarak normal bir uzayın ayrık iki $A$ ve $B$ kapalı kümesinin ayrık kapalı komşulukları olduğunu gösterin.

## Yakınsama ve dönüm noktası

10. $[0, \omega_1]$ uzayında sayılabilir ordinallerin hiçbir dizisi neden $\omega_1$'e yakınsamaz? $\omega_1$'e yakınsayan, sayılabilir ordinallerden oluşan bir ağ verin.
11. Kompaktlığı ultrafiltrelerle betimleyen teoremi ifade edin. Bunu kullanarak Tychonoff teoremini ispatlayın ve ispatın kullandığı, ultrafiltreler ve çarpımlar hakkındaki olguları adlandırın.
12. Soru 11'deki ispat seçim aksiyomunu nerede kullanır? Kelley teoremi ne söyler? Kompakt Hausdorff uzayların çarpımları için hangi daha zayıf ilke yeterlidir?

## Metrikler ve dönüşüm uzayları

13. Sorgenfrey doğrusu regülerdir, birinci sayılabilirdir ve ayrılabilirdir. Metriklenebilir olmadığını gösterin. Bu, Urysohn metriklenebilirlik teoreminin varsayımı hakkında ne söyler?
14. İrrasyonel sayıların tam metriklenebilir bir uzay oluşturduğunu ve $\mathbb{Q}$ kümesinin $\mathbb{R}$ içinde bir $G_\delta$ kümesi olmadığını gösterin.
15. $X$ yerel kompakt bir Hausdorff uzayı olsun. $C(X, \mathbb{R}^n)$ uzayının yol bağlantılı olduğunu gösterin. $C(\mathbb{R}, \mathbb{R})$ içinde, $c \in \mathbb{R}$ olmak üzere $x \mapsto \sin(x + c)$ dönüşümlerinin ailesinin kapanışı kompakt mıdır?

## Nereden başlamalı

Soru 10, 11 ve 12 de aralarında olmak üzere 12 ya da daha fazla soruyu doğru yaptıysanız dönüm noktasına ulaştınız ve @sec:g1-where-next içindeki ciltlere hazırsınız. Bir soruyu yanlış yaptıysanız cevabının belirttiği kısımları okuyun ve soruyu yeniden çözün. Bir grubun iki ya da daha fazla sorusunu yanlış yaptıysanız, o kesimin bölümlerini, 2. düzeydeki alıştırmalarıyla birlikte yeniden okuyun.
