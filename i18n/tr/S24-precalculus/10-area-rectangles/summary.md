---
title: Özet
source: content/S24-precalculus/10-area-rectangles/summary.md
source_hash: "81def888"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $[a, b]$ aralığında $f \ge 0$ eğrisinin altındaki alanı bulmak için aralığı genişliği $\Delta x = \frac{b - a}{n}$ olan $n$ şeride bölün. Bölme noktaları $x_k = a + k\,\Delta x$ olsun. Sol toplam $L_n = \Delta x \sum_{k=0}^{n-1} f(x_k)$ ve sağ toplam $R_n = \Delta x \sum_{k=1}^{n} f(x_k)$, dikdörtgenlerin alanlarını toplar.
2. Artan bir $f$ için $L_n \le A \le R_n$ olur. Azalan bir $f$ için sıra tersine döner. Aradaki fark $|R_n - L_n| = \frac{|f(b) - f(a)|\,(b - a)}{n}$ olur, bu yüzden iki toplamın her birinin hatası $\frac1n$ gibi küçülür.
3. Kareler ve küpler toplamı ile sıkıştırma kullanılarak $x$, $x^2$ ve $x^3$ eğrilerinin altında 0'dan $b$'ye kadar kalan alanlar sırasıyla $\frac{b^2}{2}$, $\frac{b^3}{3}$ ve $\frac{b^4}{4}$ bulunur.
4. $y = x^2$ parabolünden $x = a$ ile $x = b$ arasındaki bir kirişle ayrılan parabol kesitinin alanı $\frac{(b - a)^3}{6}$ olur. Bu alan, kesitin içindeki üçgenin $\frac43$ katıdır (Arşimet).
5. $\frac1x$ eğrisinin altında $c$'den $ct$'ye kadar kalan alan, 1'den $t$'ye kadar kalan alana eşittir. Böylece 1'den $t$'ye kadar kalan alan, logaritmanın çarpım kuralına uyar. Tablolar bu alanın $\ln t$ olduğunu gösterir, N1 bunu ispatlar. Örneğin 1'den 2'ye kadar kalan alan $\ln 2 = 0.693$ olur.
6. Orta nokta toplamı $M_n$ yükseklikleri şeritlerin ortalarından alır. Yamuk toplamı $T_n = \frac{L_n + R_n}{2}$ ise kirişleri kullanır. İkisi de doğrular için tam sonuç verir ve hataları $\frac{1}{n^2}$ gibi küçülür. Yukarı doğru eğrilen bir grafik için $M_n \le A \le T_n$ olur.
7. Değişen bir süratle alınan yol, sürat grafiğinin altındaki alandır. İşareti olan hız kullanıldığında konumdaki değişim işaretli alandır, alınan yol ise toplam alandır.
8. $f$ fonksiyonunun $a$'dan başlayan alan fonksiyonu $A(x)$, $a$'dan $x$'e kadar olan işaretli alandır. Artan bir $f$ için $f(x) \le \frac{A(x + h) - A(x)}{h} \le f(x + h)$ olur, bu yüzden alan fonksiyonunun eğimi eğrinin yüksekliğidir.
9. $a$'dan $b$'ye kadar bir alan bulmak için eğimi $f$ olan bir $G$ fonksiyonu tahmin edin. O zaman alan $G(b) - G(a)$ olur. Eğimler ile alanlar arasındaki bu bağ, analizin özüdür.

## Semboller

$\Delta x = \frac{b - a}{n}$ bir şeridin genişliğidir ve $x_k = a + k\,\Delta x$ bölme noktalarıdır. $L_n$, $R_n$, $M_n$ ve $T_n$, $n$ şeritle bulunan sol, sağ, orta nokta ve yamuk toplamlarıdır. $m_k$, $k$. şeridin ortasıdır. $A(x)$ alan fonksiyonudur. $H_n = 1 + \frac12 + \dots + \frac1n$ ise @exr:are-harmonic alıştırmasında geçer.
