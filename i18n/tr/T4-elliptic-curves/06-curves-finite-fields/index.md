---
title: Sonlu cisimler üzerinde eğriler ve Hasse sınırı
source: content/T4-elliptic-curves/06-curves-finite-fields/index.md
source_hash: "787aa0a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_{101}$ cismi üzerinde $y^2 = x^3 + x + 1$ eğrisinin 104 afin noktası ve $O$ noktası vardır, yani toplam 105 noktası vardır (@fig:ecff-opening). Rastgele seçilen bir $x$ için $x^3 + x + 1$ denemelerin yaklaşık yarısında bir kare olur ve o zaman iki nokta elde edilir. Bu yüzden $\mathbb{F}_p$ üzerinde yaklaşık $p + 1$ nokta bekleriz ve 105, $102$'ye yakındır.

::: figure fig:ecff-opening {fig=t4-ecff-opening width=0.8}
$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin 104 afin noktası, $0 \le x, y \le 100$ ızgarasında çizilmiştir. $(x, y)$ ve $(x, 101 - y)$ noktaları eğri üzerinde birlikte bulunduğundan resim $y = 50.5$ doğrusuna göre simetriktir. $(0, 1)$ noktası işaretlenmiştir.
:::

Ne kadar yakın? Helmut Hasse 1933'te hatanın en çok $2\sqrt{p}$ olduğunu ispatladı. Burada $2\sqrt{101} \approx 20.1$ ve hata 3'tür. Emil Artin bu sınırı 1924 tarihli tezinde birçok örneğe dayanarak tahmin etmişti. İspat, cebirsel kapanış üzerindeki noktalarda $(x, y) \mapsto (x^p, y^p)$ dönüşümünü kullanır. Bu dönüşüm grubun bir homomorfizmasıdır ve $\mathbb{F}_p$ üzerindeki noktalar onun sabit bıraktığı noktalardır.

Aynı dönüşüm, yalnızca $p + 1 - \#E(\mathbb{F}_p)$ sayısından yola çıkarak her $\mathbb{F}_{p^n}$ genişlemesi üzerindeki noktaları verir. Eğrinin zeta fonksiyonunu bir rasyonel fonksiyon yapar ve Hasse sınırı Riemann hipotezinin benzeri olur. Bölüm ayrıca grubun biçimini bulur: en çok iki devirli grubun çarpımı.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Legendre sembolüyle bir eğrinin $\mathbb{F}_p$ üzerindeki noktalarını saymak;
- Frobenius dönüşümünün, sabit noktaları $E(\mathbb{F}_q)$ olan bir homomorfizma olduğunu ispatlamak;
- Bölüm 9'daki derece olgularını kabul ederek, Hasse sınırını $\varphi - 1$ dönüşümünün derecesinden ispatlamak;
- Hasse aralığında bebek adımları ve dev adımlarla bir noktanın mertebesini bulmak;
- bir eğrinin süpertekil olup olmadığına karar vermek ve bunu $y^2 = x^3 - x$ ile $y^2 = x^3 + 1$ için ispatlamak;
- $\#E(\mathbb{F}_p)$ sayısından $\#E(\mathbb{F}_{p^n})$ sayısını ve zeta fonksiyonunu hesaplamak.

## Ön koşullar

Bölüm 2'den [[elliptic-curve-field|cisim üzerinde eliptik eğriler]] (@def:glaw-elliptic-curve), grup işlemi (@thm:glaw-group-law) ve toplama formülleri (@prop:glaw-formulas) gerekir. Bölüm 3'ten $E[n]$ burulma alt grubu (@def:tors-torsion-point) ve mod $p$ indirgeme (@def:tors-reduction) gerekir. A5'ten [[frobenius-automorphism|Frobenius otomorfizması]] (@def:ffld-frobenius) ve $\mathbb{F}_p$ cisminin cebirsel kapanışının alt cisimleri (@prop:aclo-fpbar) gerekir. A3'ten sonlu değişmeli gruplar (@thm:fab-structure) gerekir. T1'den [[legendre-symbol|Legendre sembolü]] (@def:qres-legendre, @thm:qres-euler-criterion) ve [[baby-step-giant-step|bebek adımları ve dev adımları]] (@alg:ord-bsgs) gerekir.
