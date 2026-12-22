---
title: "İlkel özyinelemeli fonksiyonlar ve Ackermann fonksiyonu"
source: content/F5-computability/03-primitive-recursion/index.md
source_hash: "11f36974"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 ve 2, bir algoritmayı çalışan bir makine olarak anlattı. Bu bölüm, hiçbir makine kullanmadan geniş bir algoritma sınıfını anlatıyor. Hesaplama gerektirmeyen üç tür fonksiyonla başlayın: $0$ sabiti, ardıl fonksiyonu $x + 1$ ve bir argümanı seçen izdüşümler. Sonra sınıfı iki kurala göre kapatın: fonksiyonları fonksiyonların içine koyun ve bir fonksiyonu son argümanı üzerinden özyineleme ile tanımlayın. Böyle elde edilen fonksiyonlar ilkel özyinelemeli fonksiyonlardır. Toplama, çarpma, kuvvetler, asallar ve Bölüm 1'deki dizi kodları bunların arasındadır. Pratikte karşılaşılan sayı teorisi fonksiyonlarının hemen hepsi de öyledir. Hepsi tamdır ve hepsi hesaplanabilirdir. Her birinin çalışma süresi için tanımından okunabilen bir sınır vardır.

Bunlar hesaplanabilir tam fonksiyonların hepsi midir? Hayır. @fig:prec-opening, Ackermann ile Péter'in bunu ispatlamak için kullandığı fonksiyonu gösteriyor. İlk satırları $n + 1$, $n + 2$ ve $2n + 3$'tür; yavaş ve zararsızdır. $m = 3$ satırı $2^{n + 3} - 3$'tür ve $m = 4$ satırı $2$'nin kuvvetlerinden oluşan bir kuledir. Yığın kullanan bir program her değeri hesaplar ama hiçbir ilkel özyinelemeli fonksiyon $n \mapsto A(n, n)$ kadar hızlı büyümez.

::: figure fig:prec-opening {fig=f5-prec-opening width=1.0}
@def:prec-ackermann içindeki Ackermann-Péter fonksiyonunun $m, n \le 4$ için $A(m, n)$ değerleri. Her satır, bir önceki satırın yinelenmesidir: $A(m + 1, n + 1) = A(m, A(m + 1, n))$. $m = 0, 1, 2, 3$ satırları $n + 1$, $n + 2$, $2n + 3$ ve $2^{n + 3} - 3$'tür. $m = 4$ satırında $A(4, n)$ değeri, $n + 3$ tane ikiden oluşan bir kulenin $3$ eksiğidir: $A(4, 0) = 2^{2^{2}} - 3 = 13$, $A(4, 1) = 2^{2^{2^{2}}} - 3 = 65\,533$ ve $A(4, 2) = 2^{65\,536} - 3$ sayısı $19\,729$ ondalık basamaklıdır.
:::

İlk kısım başlangıç fonksiyonlarını ve bileşkeyi kurar, ikinci kısım ilkel özyinelemeyi ekler ve bu biçimde tanımlanan her fonksiyonun hesaplanabilir olduğunu ispatlar. Üçüncü kısım yüklemleri ve sınırlı aramayı kurar, Bölüm 1'deki kodların ilkel özyinelemeli olduğunu gösterir. Dördüncü kısım, her döngünün tur sayısının döngüye girişte belirlendiği LOOP adlı bir programlama dili verir ve bu dilin hesapladığı fonksiyonların tam da ilkel özyinelemeli fonksiyonlar olduğunu ispatlar. Beşinci kısım, bir özyinelemenin önceki bütün değerlere bakmasına izin verir. Altıncı kısım Ackermann-Péter fonksiyonunu inceler: bu fonksiyon hesaplanabilirdir ve her ilkel özyinelemeli fonksiyondan daha hızlı büyür. Yedinci kısım aynı türden bir sonucu köşegen yöntemiyle ispatlar ve Bölüm 4'teki kısmi fonksiyonlara götüren dersi çıkarır. `examples/F5/prec` Go paketi, ilkel özyinelemeli terimleri değerlendirir ve çağrıları sayar, LOOP programlarını çalıştırır ve Ackermann-Péter fonksiyonunu bir yığınla hesaplar. Böylece metindeki her sayıyı kendiniz kontrol edebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- başlangıç fonksiyonlarından bileşke ve ilkel özyineleme ile fonksiyonlar kurmak ve bir fonksiyonun türetim ağacını çizmek;
- bir fonksiyonun ya da bir yüklemin ilkel özyinelemeli olduğunu kapanış kurallarıyla ispatlamak: sınırlı toplamlar ve çarpımlar, sınırlı niceleyiciler, durumlara göre tanım ve sınırlı minimizasyon;
- asalların, $n$. asalın ve Bölüm 1'deki dizi kodlarının ilkel özyinelemeli olduğunu göstermek;
- LOOP programları yazmak ve LOOP programlarıyla ilkel özyinelemeli tanımlar arasında iki yönde çeviri yapmak;
- bir fonksiyonu değerler geçmişi özyinelemesiyle tanımlamak ve onu dizi kodlarıyla ilkel özyinelemeye indirgemek;
- Ackermann-Péter fonksiyonunun değerlerini elle ve bir yığınla hesaplamak, monotonluğunu ispatlamak ve her ilkel özyinelemeli fonksiyondan daha hızlı büyüdüğünü ispatlamak;
- hesaplanabilir tam fonksiyonların hiçbir hesaplanabilir listesinin hesaplanabilir tam fonksiyonların hepsini birden içermediğini açıklamak.

## Ön koşullar

Bölüm 1'den yazmaç programlarını ve hesaplanabilir fonksiyonları (@def:rgm-program, @def:rgm-computable), @prop:rgm-macro içindeki makroları, karar verilebilir kümeleri (@def:rgm-decidable), $\pi$ eşlemesini ve dizi kodlarını (@eq:rgm-pairing, @thm:rgm-sequence-coding) bilmeniz gerekir. F1'den tümevarımı ve özyineleme ile tanımları (@prop:recursion-unique) bilmeniz gerekir. D12'deki Ackermann fonksiyonu (@def:dsu-ackermann) ve F2'deki formüllerin kodlanması (@def:inc-godel-number) bu bölümün fonksiyonlarının yanında görünür. Bölüm, bunlardan kullandığı şeyleri hatırlatır.
