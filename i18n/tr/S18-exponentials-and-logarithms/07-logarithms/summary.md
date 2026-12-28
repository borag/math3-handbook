---
title: Özet
source: content/S18-exponentials-and-logarithms/07-logarithms/summary.md
source_hash: "fe6b83c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $b > 0$ ve $b \ne 1$ için $b^x = y$ denkleminin, $y > 0$ olduğunda tek bir gerçek çözümü vardır, $y \le 0$ olduğunda hiç çözümü yoktur. Ondalık basamakları adım adım arayarak çözüme yaklaşırız; aramanın her adımı tam sayı üslü iki kuvveti karşılaştırır: ancak ve ancak $b^p < y^q$ ise $b^{p/q} < y$ olur.
2. $b > 0$, $b \ne 1$ ve $y > 0$ için $\log_b y$ logaritması, $b^x = y$ olan $x$ üssüdür. Başka hiçbir durumda tanımlı değildir. Logaritma bir üstür: $2^3 = 8$ olduğu için $\log_2 8 = 3$.
3. Üstel fonksiyon ile logaritma fonksiyonu birbirinin tersidir: $y > 0$ için $b^{\log_b y} = y$ ve her gerçek $x$ için $\log_b b^x = x$. Özel olarak $\log_b 1 = 0$ ve $\log_b b = 1$.
4. Onluk logaritma $\log y = \log_{10} y$ ile gösterilir ve $\log 10^k = k$ olur. $n \ge 1$ doğal sayısı $k + 1$ basamaklıdır; burada $k$, $\log n$ sayısının tam kısmıdır. Böylece $\log 2^{100} = 30.10\ldots$ olan $2^{100}$ sayısı 31 basamaklıdır.
5. Doğal logaritma $\ln y = \log_e y$ ile gösterilir. $b^h = e^{h \ln b}$ olduğundan, $y = b^x$ eğrisinin $(0, 1)$ noktasındaki eğimi $\ln b$ olur: 2 tabanı için yaklaşık $0.693$.
6. $x \mapsto \log_b x$ logaritma fonksiyonu, $x \mapsto b^x$ fonksiyonunun tersidir. Tanım kümesi bütün $x > 0$ sayılarıdır, görüntü kümesi bütün gerçek sayılardır. Grafiği, $b^x$ grafiğinin $y = x$ doğrusuna göre simetriğidir ve $(1, 0)$ ile $(b, 1)$ noktalarından geçer.
7. $b > 1$ için logaritma fonksiyonu artandır. $x$ sağdan 0'a yaklaşırken değerleri sınırsız azalır; $x$ büyürken sınırsız artar, ama yavaş artar. $\log_{1/b} x = -\log_b x$ olduğundan, 0 ile 1 arasındaki bir taban azalan bir logaritma verir.
8. Tam sayı kuvvetlerinin karşılaştırmaları, bir logaritmayı iki kesir arasına sıkıştırır: $3^2 > 2^3$ ve $3^5 < 2^8$ eşitsizlikleri $\frac{3}{2} < \log_2 3 < \frac{8}{5}$ sonucunu verir.
9. $\log_2 3$ sayısı rasyonel değildir, çünkü $2^p = 3^q$ eşitliği bir çift sayıyı bir tek sayıya eşitlerdi. Bu yüzden müzikteki hiçbir beşli zinciri tam sayıda oktavla kapanmaz.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\log_b y$ | $y$ sayısının $b$ tabanına göre logaritması: $b^x = y$ olan $x$ üssü | @sec:logd-definition |
| $\log y$ | onluk logaritma, $\log_{10} y$ | @sec:logd-common-natural |
| $\ln y$ | doğal logaritma, $\log_e y$ | @sec:logd-common-natural |
