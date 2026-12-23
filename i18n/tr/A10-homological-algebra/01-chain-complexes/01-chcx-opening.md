---
title: "d² = 0 olduğunda geriye ne kalır"
source: content/A10-homological-algebra/01-chain-complexes/01-chcx-opening.md
source_hash: "e1fc13ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Türev

$k$ bir cisim olsun ve $k[x]$ uzayının, elemanlarını $g\,dx$ diye yazdığımız ikinci bir kopyası için $k[x]\,dx$ yazın. Türev şu doğrusal dönüşümdür:
$$ d\colon k[x] \to k[x]\,dx, \qquad d(x^n) = n\,x^{n-1}\,dx . $$ {#eq:chcx-derivative}
$d$'nin bir izomorfizma olmaktan ne kadar uzak olduğunu iki uzay ölçer: $H^0$ çekirdeği ve $H^1$ koçekirdeği. $d$ dönüşümü her tek terimliyi bir tek terimlinin bir katına gönderir ve farklı tek terimliler farklı tek terimlilerin katlarına gider. Demek ki $H^0$'ın bir tabanı, $k$'de $n = 0$ olan $x^n$'lerden oluşur; $H^1$'in bir tabanı ise $n \geq 1$ olan ve $k$'de $n = 0$ olan $x^{n-1}\,dx$'lerin sınıflarından oluşur.

$\mathbb{Q}$ üzerinde yalnızca $n = 0$, $0$'dır. Demek ki $H^0 = \mathbb{Q}$ ve $H^1 = 0$'dır: iki sonsuz uzaydan geriye tek bir doğru kalır. $\mathbb{F}_3$ üzerinde $H^0$ uzayının tabanı $1, x^3, x^6, \dots$, $H^1$'in tabanı $x^2\,dx, x^5\,dx, x^8\,dx, \dots$'tir. $H^1$'in elemanları, integrali olmayan $g\,dx$ formlarıdır. İki cevap aynı formüle aittir, dolayısıyla kohomoloji cismin karakteristiğini görür.

## Bir üçgen ve bir sıfırlar tablosu

A6 ikinci bir örneği hesaplar (@prop:exsq-circle-homology). İçi dolu üçgenin üç köşesi, üç ayrıtı ve bir yüzü vardır ve $0 \to \mathbb{Z} \to \mathbb{Z}^3 \to \mathbb{Z}^3 \to 0$ kompleksinin yedi elemanlı bir tabanı vardır. Homolojisi $0$ derecesinde $\mathbb{Z}$, $1$ ve $2$ derecelerinde $0$'dır. Bu, tek bir noktanın homolojisidir.

Üçüncü örnekte geriye hiçbir şey kalmaz. Şu sonu olmayan dizide
$$ \cdots \to \mathbb{Z}/4 \xrightarrow{\ 2\ } \mathbb{Z}/4 \xrightarrow{\ 2\ } \mathbb{Z}/4 \to \cdots $$ {#eq:chcx-periodic}
her dönüşümün çekirdeği $\{0, 2\}$, her dönüşümün görüntüsü de $\{0, 2\}$'dir. Demek ki bir çekirdeğin bir görüntüye göre her bölüm grubu, sıfır gruplarının dizisinde olduğu gibi, $0$'dır. Şimdi $- \otimes \mathbb{Z}/2$ funktörünü uygulayın. Her grup $\mathbb{Z}/2$ olur ve her dönüşüm, $\mathbb{Z}/2$ üzerinde $2$ ile çarpma olur; bu da $0$'dır. Bölüm grubu artık her derecede $\mathbb{Z}/2$'dir. Funktör, birinci hesabın göstermediği bir şeyi gördü.

## İki soru

Bu örnekler bölüme yol gösterir.

1. İki kompleksin kohomolojisi ne zaman, her toplamsal funktörün koruduğu bir nedenle aynıdır? @sec:chcx-homotopy bunu homotopilerle yanıtlar. $\mathbb{Q}$ üzerindeki türev ve üçgen bu türdendir.
2. Kohomoloji üzerinde bir izomorfizma olan ve hakkında başka bilgimiz olmayan bir morfizmaya ne deriz? @sec:chcx-quasi-isomorphisms bunu yanıtlar. @eq:chcx-periodic kompleksinden sıfıra giden morfizma bu türdendir ve birinci türden değildir.

Sonraki bölümler bir modülün yerine, terimleri daha iyi olan bir kompleks koyar ve sonra bir funktör uygular. Birinci kavram, cevabın seçime bağlı olmadığını gösterir. İkincisi, cevabın bilgi taşımasının nedenidir.

::: check chk:chcx-opening
1. $k = \mathbb{F}_2$ olsun. Türev için $H^0$'ın ve $H^1$'in birer tabanını yazın.
2. @eq:chcx-periodic dizisinde $\mathbb{Z}/4$ ve $2$ dönüşümü yerine $\mathbb{Z}/8$ ve $4$ dönüşümünü koyun. Bir dönüşümün çekirdeğinin, bir önceki dönüşümün görüntüsüne göre bölüm grubu nedir?
:::
