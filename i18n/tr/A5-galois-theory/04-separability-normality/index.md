---
title: Ayrılabilirlik ve normallik
source: content/A5-galois-theory/04-separability-normality/index.md
source_hash: "68882f33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, bir parçalanma cisminin otomorfizmalarını saydı ve @thm:splf-aut-bound, $f$ polinomunun kökleri birbirinden farklı olduğunda $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ eşitliğini verdi. İki şey bu eşitliği bozabilir. Polinomun katlı bir kökü olabilir, bu durumda yer değiştirecek daha az kök vardır. Ya da cisim, indirgenemez bir polinomun bazı köklerini içerip bazılarını içermeyebilir: $\mathbb{Q}(\sqrt[3]{2})$ cismi 2'nin bir küp kökünü içerir, diğer ikisini içermez. Bu bölüm, bu durumları dışarıda bırakan iki koşulu adlandırır: ayrılabilir ve normal.

İlk üç kısım katlı köklerle ilgilidir. $\mathbb{R}$ üzerinde bir çift katlı kök, grafiğin eksene değdiği bir noktadır ve orada türev de 0'dır (@fig:sepn-opening). Herhangi bir cisim üzerinde, polinomun türevi için kuralı alırız ve limitleri bırakırız. O zaman bir kök, ancak ve ancak $f'$ polinomunun da kökü ise katlıdır ve $f$ ile $f'$ polinomlarının en büyük ortak böleni, hiçbir kök bulmadan katlı kökleri bulur.

::: figure fig:sepn-opening {fig=a5-sepn-opening width=0.95}
Solda: $f = x^3 - 3x + 2 = (x - 1)^2(x + 2)$ polinomunun grafiği, yarı yükseklikte çizilmiştir. Ekseni $-2$ noktasında keser ve çift katlı kök olan 1 noktasında eksene değer. Sağda: $f' = 3x^2 - 3$ polinomunun grafiği, yüksekliğinin üçte birinde çizilmiştir ve $-1$ ile 1 noktalarında 0 değerini alır. Kesikli doğru, $f$ ile $f'$ polinomlarının ortak kökü olan 1'i gösterir.
:::

Karakteristik 0'da indirgenemez bir polinomun katlı kökü olmaz. Karakteristik $p$'de olabilir: rasyonel fonksiyonların $\mathbb{F}_p(t)$ cismi üzerinde $x^p - t$ indirgenemezdir ve katlılığı $p$ olan tek bir kökü vardır. Bunun olamadığı cisimlere mükemmel denir ve sonlu cisimler bunların arasındadır.

Son üç kısım normal genişlemelere döner. Bunlar, içinde bir kökü bulunan her indirgenemez polinomun bütün köklerini de içeren genişlemelerdir. Bunlar tam olarak parçalanma cisimleridir. Gömmelerin sayılması, $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ eşitliğinin ancak ve ancak $L/K$ normal ve ayrılabilir olduğunda geçerli olduğunu gösterir. Bölüm 6'nın Galois dediği genişlemeler bunlardır. Bölüm, ilkel eleman teoremiyle biter: sonlu bir ayrılabilir genişleme tek bir elemanla üretilir, örneğin $\mathbb{Q}(\sqrt 2, \sqrt 3)$ için $\sqrt 2 + \sqrt 3$.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi bir cisim üzerinde bir polinomun formal türevini hesaplamak ve $\gcd(f, f')$ ile katlı köklerini bulmak;
- indirgenemez bir polinomun ayrılabilir olup olmadığına karar vermek ve $\mathbb{F}_p(t)$ üzerinde ayrılamaz bir polinom vermek;
- karakteristik 0 olan cisimlerin ve sonlu cisimlerin mükemmel olduğunu ispatlamak;
- bir genişlemenin normal olup olmadığına karar vermek ve sonlu bir genişlemenin normal kapanışını bulmak;
- sonlu bir genişlemenin büyük bir cisme gömmelerini saymak ve bu sayıyı ayrılabilirliği ve normalliği test etmek için kullanmak;
- sonlu bir ayrılabilir genişlemenin ilkel elemanını bulmak ve $\mathbb{F}_p(s, t)/\mathbb{F}_p(s^p, t^p)$ genişlemesinin neden ilkel elemanı olmadığını açıklamak.

## Ön koşullar

Bölüm 1'den [[element-minimal-polynomial|bir elemanın minimal polinomunu]], $K(\alpha)$ cisminin derecesini (@thm:fext-degree-minpoly) ve kule yasasını ve onun sonucunu (@cor:fext-degree-divides) bilmeniz gerekir. Bölüm 2'den [[splitting-field|parçalanma cisimlerini]], izomorfizmaların genişletilmesini (@thm:splf-extension, @thm:splf-uniqueness) ve otomorfizmalar için sınırı (@thm:splf-aut-bound) bilmeniz gerekir. A4'ten bir cismin [[characteristic|karakteristiğini]], [[frobenius-map|Frobenius dönüşümünü]] (@prop:idom-frobenius-hom) ve $\mathbb{F}_p(t)$ kesirler cismini bilmeniz gerekir. S17'den [[polynomial-gcd|iki polinomun en büyük ortak bölenini]] ve Öklid algoritmasını (@thm:pdiv-euclid) bilmeniz gerekir. Analizdeki türev, bu bölümdeki formal türevin modelidir.
