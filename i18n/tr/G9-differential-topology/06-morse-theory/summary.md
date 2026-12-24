---
title: Özet
source: content/G9-differential-topology/06-morse-theory/summary.md
source_hash: "ce5646bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kritik noktada ikinci türevler, teğet uzay üzerinde simetrik bir çift doğrusal form oluşturur. Bu form dejenere değilse nokta yozlaşmamıştır ve indeks, negatif yönlerin sayısıdır (@def:mrse-index).
- İndeksi $\lambda$ olan yozlaşmamış bir kritik noktanın yakınında bir fonksiyon, uygun bir haritada $f(p) - x_1^2 - \dots - x_\lambda^2 + x_{\lambda+1}^2 + \dots + x_n^2$ biçimindedir (@thm:mrse-morse-lemma). Dolayısıyla böyle noktalar yalıtılmıştır (@cor:mrse-isolated).
- $\mathbb{R}^N$'nin bir altmanifoldu ve hemen her $\mathbf{a}$ için $f + \mathbf{a} \cdot \mathbf{x}$ fonksiyonu bir Morse fonksiyonudur (@thm:mrse-existence). Sınırı olmayan her manifoldun alttan sınırlı, has bir Morse fonksiyonu vardır (@cor:mrse-proper). $\partial X = V \sqcup V'$ olan kompakt bir manifold üzerinde, $0$ değerini $V$ üzerinde, $1$ değerini $V'$ üzerinde alan bir Morse fonksiyonu vardır (@cor:mrse-cobordism).
- $\partial X = \emptyset$ olsun. $f^{-1}([a, b])$ kompaktsa ve hiçbir kritik nokta içermiyorsa $f^{-1}(a) \times [a, b]$ çarpımına difeomorftur ve $X_a$, $X_b$'nin bir deformasyon retraktıdır (@thm:mrse-regular-interval).
- Gradyan benzeri bir alan, indeksi $\lambda$ olan her kritik noktaya $\lambda$ boyutlu bir inen disk ve $n - \lambda$ boyutlu bir çıkan disk verir (@def:mrse-discs, @prop:mrse-discs).
- Tam olarak iki kritik noktası olan bir Morse fonksiyonuna sahip kapalı bir manifold, bir küreye homeomorftur (@thm:mrse-reeb).
- İndeksi $\lambda$ olan bir kritik nokta, homotopi farkıyla, $\lambda$ boyutlu bir hücre yapıştırır (@thm:mrse-cell). Dolayısıyla kapalı bir manifold, her kritik nokta için bir hücresi olan bir CW kompleksine homotopi denktir (@thm:mrse-cw).
- Kritik noktaların $c_k$ sayıları ve Betti sayıları $c_k \geq b_k$ eşitsizliğini, güçlü eşitsizlikleri ve $\sum (-1)^k c_k = \chi(M)$ eşitliğini sağlar (@thm:mrse-inequalities). Hiçbir iki indeksin farkı tam olarak $1$ değilse $H_k(M; \mathbb{Z})$ serbesttir ve rankı $c_k$'dir (@cor:mrse-lacunary).
- $\sum j|z_j|^2$ fonksiyonunun $\mathbb{C}P^n$ üzerindeki indeksleri $0, 2, \dots, 2n$'dir (@ex:mrse-cpn) ve $\operatorname{tr}(DX)$ izinin $SO(3)$ üzerindeki indeksleri $0, 1, 2, 3$'tür (@ex:mrse-so3).
- Karmaşık boyutu $n$ olan tekil olmayan bir afin varyete üzerinde uzaklığın karesinin yalnızca $n$'yi aşmayan indeksleri vardır. Dolayısıyla varyete, boyutu en çok $n$ olan sonlu bir CW kompleksine homotopi denktir (@prop:mrse-half-index, @thm:mrse-affine-varieties).
- Bir bilgisayar, bir trigonometrik polinomun bütün kritik noktalarını kareler üzerinde iki testle bulur (@alg:mrse-critical-points). Bir hücre kompleksi üzerinde fonksiyonun yerini ayrık bir gradyan alır ve kritik hücreler homolojiyi verir (@thm:mrse-discrete, @alg:mrse-discrete-gradient).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Hess}_p f$ | $f$'nin bir $p$ kritik noktasındaki Hessiyeni | @sec:mrse-lemma |
| $X_a$ | $X$'in, $f$'nin en çok $a$ olduğu noktaları | @sec:mrse-regular |
| $D_-(p)$, $D_+(p)$ | bir $p$ kritik noktasının inen diski ve çıkan diski | @sec:mrse-regular |
| $S_-(p)$, $S_+(p)$ | bu disklerin sınır küreleri | @sec:mrse-regular |
| $c_\lambda$ | indeksi $\lambda$ olan kritik noktaların sayısı | @sec:mrse-cells |
| $L_p$ | bir $p$ noktasına uzaklığın karesi | @sec:mrse-affine |
| $[\sigma : \tau]$ | $\tau$ hücresinin $\sigma$'nın sınırındaki katsayısı | @sec:mrse-computing |
| $n(\sigma, \tau)$ | $\sigma$'dan $\tau$'ya giden yolların ağırlıklarının toplamı | @sec:mrse-computing |
