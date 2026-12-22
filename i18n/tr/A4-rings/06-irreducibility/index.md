---
title: Polinomlar için indirgenemezlik testleri
source: content/A4-rings/06-irreducibility/index.md
source_hash: "7105644b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5, $\mathbb{Z}[x]$ ve $\mathbb{Q}[x]$ halkalarında tek türlü çarpanlama olduğunu ispatladı ve Gauss lemması bu iki halkayı birbirine bağlar. Ama ispat, çarpanların nasıl bulunacağını ya da verilen bir polinomun hiç çarpanı olmadığının nasıl gösterileceğini söylemez. Derecesi 4 ve 5 olan şu üç polinoma bakın:
$$ x^4 + 4 , \qquad x^4 + 1 , \qquad x^5 - x - 1 . $$
Hiçbirinin rasyonel kökü yoktur. Yine de birincisi çarpanlarına ayrılır: $x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2)$. Diğer ikisi $\mathbb{Q}$ üzerinde indirgenemezdir, ama her biri için ayrı bir argüman gerekir. Bu bölüm bu argümanları bir testler kümesinde toplar (@fig:irrt-opening).

::: figure fig:irrt-opening {fig=a4-irrt-opening width=0.95}
$\mathbb{Z}[x]$ içindeki ilkel bir $f$ polinomu için bu bölümün testlerinin bir şeması. Solda: yukarıdan başlayan sorular. Derecesi 2 ve 3 olan polinomlar için yalnızca kök aramak yeter. Sonra küçük asallar modülünde indirgeme gelir, sonra $x \mapsto x + a$ kaydırmasından sonra Eisenstein ölçütü, en sonda da çarpanların tam bir araması. Sağda: üç örnek polinomun her birinin cevabını hangi adımda aldığı.
:::

İlk test en eskisidir. Bir cisim üzerinde derecesi 2 ya da 3 olan bir polinom, ancak ve ancak kökü varsa çarpanlarına ayrılır ve Bölüm 5'teki rasyonel kök testi bütün rasyonel kökleri bulur. İkinci test polinomu bir $p$ asalı modülünde okur. $\mathbb{Z}$ üzerindeki bir çarpanlama, $p$ modülünde bir çarpanlama verir. Bu yüzden $p$ modülünde indirgenemez olan bir polinom $\mathbb{Z}$ üzerinde de indirgenemezdir. Üçüncü test Eisenstein ölçütüdür. Yalnızca katsayıların bir asala bölünebilirliğini sorar ve onunla $x^n - 2$ ile $\Phi_p$ siklotomik polinomunun her $n$ ve her $p$ asalı için indirgenemez olduğunu ispatlarız.

İkinci test bizi $\mathbb{F}_p$ sonlu cismi üzerindeki polinomlara götürür. Her derecede yalnızca sonlu sayıda polinom vardır, bu yüzden indirgenemez olanları sayabiliriz. Gauss bu sayıyı $x^{p^n} - x$ polinomunun çarpanlarına ayrılmasından buldu. Sonra $x^4 + 1$, ikinci testin sınırlarını gösterir: $\mathbb{Q}$ üzerinde indirgenemezdir, ama her asal modülünde çarpanlarına ayrılır. Bölüm, bilgisayarların polinomları çarpanlarına ayırmak için kullandığı yöntemlerle ve T1'deki siklotomik polinomlara bir bağlantıyla biter. Bir Go paketi testleri çalıştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- derecesi 2 ya da 3 olan bir polinomun $\mathbb{Q}$ ya da $\mathbb{F}_p$ üzerinde indirgenemez olup olmadığına, kök arayarak karar vermek;
- tam sayı katsayılı bir polinomu bir asal modülünde indirgemek ve birkaç asal modülünde çarpanların derecelerini kullanarak $\mathbb{Q}$ üzerinde indirgenemezliği ispatlamak;
- Eisenstein ölçütünü ifade etmek ve ispatlamak, onu $x \mapsto x + a$ kaydırmasından sonra, örneğin $\Phi_p$ için uygulamak;
- $x^{p^n} - x$ polinomunun, $\mathbb{F}_p$ üzerinde derecesi $n$'yi bölen monik indirgenemez polinomların çarpımı olduğunu ispatlamak ve bu polinomları Gauss formülüyle saymak;
- $x^4 + 1$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez, her asal modülünde ise indirgenebilir olduğunu göstermek;
- polinomların uygulamada $\mathbb{F}_p$ ve $\mathbb{Z}$ üzerinde nasıl çarpanlarına ayrıldığını anlatmak.

## Ön koşullar

Bölüm 5'ten [[polynomial-ring|polinom halkası]] $R[x]$, bir polinomun [[polynomial-content|içeriği]], [[primitive-polynomial|ilkel polinomlar]] ve [[gauss-lemma|Gauss lemması]] ile onun sonucu gerekir: ilkel bir polinom, ancak ve ancak $\mathbb{Q}$ üzerinde indirgenemezse $\mathbb{Z}$ üzerinde indirgenemezdir (@prop:pring-irreducible-over-fraction-field). Bölüm 3'ten [[characteristic|karakteristik]] ve [[frobenius-map|Frobenius dönüşümü]], Bölüm 2'den $F[x]/(f)$ [[quotient-ring|bölüm halkası]] ve $f$ indirgenemez olduğunda bunun bir cisim olduğu bilgisi gerekir. A2, Bölüm 5'ten [[irreducible-polynomial|indirgenemez polinomlar]] ve $F[x]$ içindeki tek türlü çarpanlama gerekir. A3'ten Lagrange teoremi ve sonlu bir cismin sıfırdan farklı elemanlarının grubunun devirli olduğu bilgisi gerekir.
