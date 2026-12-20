---
title: Özet
source: content/D2-combinatorics/11-coefficient-asymptotics/summary.md
source_hash: "3c7f1ae3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $a_n/b_n \to 1$ olduğunda $a_n \sim b_n$ yazarız. Çoğu sayım $a_n \sim C K^n n^\beta$ biçimindedir. Üstel büyüme hızı $K$, $\lvert a_n \rvert^{1/n}$ dizisinin en büyük yığılma noktasıdır. $a_{n+1}/a_n$ oranları $K$'ye yakınsıyorsa kökler de yakınsar ve yaklaşma biçimi $K(1 + \beta/n)$, $\beta$ için ipucu verir.
- $\sum a_n z^n$ serisinin yakınsaklık yarıçapı $1/K$'dir ve bu, karmaşık düzlemde 0'dan $A(z)$ fonksiyonunun en yakın tekilliğine olan uzaklıktır. Katsayılar negatif olmadığında $z = R$ noktası bir tekilliktir (Vivanti ve Pringsheim).
- Kendi çemberi üzerinde katlılığı en büyük olan ($m$) bir $\rho$ baskın kökü bulunan rasyonel bir fonksiyon için $a_n \sim \frac{P(\rho)}{Q_1(\rho)(m - 1)!} n^{m-1}\rho^{-n}$ olur. Birden çok baskın kök salınımlara yol açar.
- 0'a en yakın tek bir basit $\rho$ kutbu olan bir fonksiyon için $a_n = c\rho^{-n} + O(r^{-n})$ olur. Burada $r$, bir sonraki tekilliğe olan uzaklıktan küçüktür. Sıralı küme bölüntüleri $a_n \sim n!/\bigl(2(\log 2)^{n+1}\bigr)$ bağıntısını sağlar ve $D_n$, $n!/e$ sayısına en yakın tam sayıdır.
- Eyer noktası sınırı: negatif olmayan katsayılar ve her $r$ için $a_n \le A(r)/r^n$. En iyi $r$, $rA'(r)/A(r) = n$ denkleminin çözümüdür. Bu sınır $n! \ge (n/e)^n$ eşitsizliğini, Bell sayıları için sınırları ve $p(n) \le e^{\pi\sqrt{2n/3}}$ eşitsizliğini verir.
- Eyer noktası yöntemi: $a_n$ bir çember üzerinde alınan integraldir ve eyer noktasında integrand bir Gauss fonksiyonuna yakındır. Hayman koşulları altında $a_n \sim A(r_n)/\bigl(r_n^n\sqrt{2\pi b(r_n)}\bigr)$ olur, burada $b(r) = r \, \frac{d}{dr}\frac{rA'(r)}{A(r)}$. Yöntem Stirling formülünü, Bell sayılarının ve involüsyonların asimptotiğini verir.
- Standart ölçek: $[z^n](1 - z)^{-\alpha} \sim n^{\alpha - 1}/\Gamma(\alpha)$. Flajolet ve Odlyzko'nun transfer teoremi gereğince bir karekök tekilliği $n^{-3/2}$ verir. Böylece $C_n \sim 4^n/(\sqrt\pi n^{3/2})$, $M_n \sim \frac{3\sqrt3}{2\sqrt\pi} 3^n n^{-3/2}$ olur ve köklü ağaçlar $h_n \sim C\rho^{-n}n^{-3/2}$ bağıntısını sağlar; burada $1/\rho \approx 2.9558$.
- Bölüntü sayıları $2\sqrt n - 2\log n - 6 \le \log p(n) \le \pi\sqrt{2n/3}$ eşitsizliğini ve $\log p(n) \sim \pi\sqrt{2n/3}$ bağıntısını sağlar. Hardy ve Ramanujan $p(n) \sim e^{\pi\sqrt{2n/3}}/(4\sqrt3 n)$ olduğunu ispatladı.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a_n \sim b_n$ | $n \to \infty$ iken $a_n/b_n$ oranı 1'e yakınsar | @sec:acf-exponential-growth |
