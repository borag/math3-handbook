---
title: "Özet"
source: content/N15-several-complex-variables/04-pseudoconvexity/summary.md
source_hash: "32094a60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Alt harmonik bir fonksiyon üstten yarı süreklidir ve her noktadaki değeri küçük çemberler üzerindeki ortalamayı aşmaz. O zaman eşitsizlik açık kümedeki bütün kapalı diskler için geçerlidir ve ortalamalar yarıçapla artar (@prop:plsh-subharmonic).
- Hartogs lemması bir üst limiti kompakt kümeler üzerinde düzgün yapar (@lem:plsh-hartogs). Onunla, her değişkene göre holomorf olan bir fonksiyon holomorftur (@thm:plsh-separate).
- Bir fonksiyon her karmaşık doğru üzerinde alt harmonikse çoklu alt harmoniktir. $C^2$ sınıfından bir fonksiyon için bu, Levi formunun $\ge 0$ olması demektir (@prop:plsh-levi-form).
- Maksimumlar, azalan limitler, artan dışbükey fonksiyonlar ve holomorf dönüşümler özelliği korur. Yumuşatılmış fonksiyonlar yukarıdan yaklaşır (@prop:plsh-calculus) ve yapıştırabiliriz (@lem:plsh-glue).
- Sürekli bir çoklu alt harmonik tüketme fonksiyonu varsa bir açık küme sözde dışbükeydir. $-\log d_\Omega$ fonksiyonu, kompakt kümelerin örtüleri ve diskler için süreklilik ilkesi aynı sınıfı verir (@thm:plsh-pseudoconvex).
- Sözde dışbükeylik sınırın yerel bir özelliğidir (@cor:plsh-local). Bileşenler, kesişimler, artan birleşimler, ters görüntüler ve alt düzey kümeleri için geçerlidir (@prop:plsh-operations).
- Her holomorfluk bölgesi sözde dışbükeydir (@thm:plsh-holomorphy).
- Sözde dışbükey bir bölgenin, bir kompakt kümeyi, örtüsünün bir komşuluğunun dışından ayıran, pürüzsüz ve kesin çoklu alt harmonik bir tüketme fonksiyonu vardır (@thm:plsh-exhaustion).
- $C^2$ sınıfından bir sınır için sözde dışbükeylik, karmaşık teğet vektörler üzerindeki Levi koşuludur (@thm:plsh-levi). Güçlü sözde dışbükey bir noktanın yakınında bölge, uygun holomorf koordinatlarda dışbükeydir (@prop:plsh-narasimhan).
- Bağlantılı bir açık küme üzerindeki tüp, ancak ve ancak açık küme dışbükeyse sözde dışbükeydir (@thm:plsh-tube). Bir Hartogs bölgesi, ancak ve ancak tabanı sözde dışbükeyse ve fonksiyonu çoklu alt harmonikse sözde dışbükeydir (@prop:plsh-hartogs-domain).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M_v(a, r)$ | $v$'nin merkezi $a$, yarıçapı $r$ olan çember üzerindeki ortalaması | @sec:plsh-subharmonic |
| $v_\varepsilon$, $\kappa$ | yumuşatılmış bir fonksiyon ve yumuşatıcı | @sec:plsh-subharmonic |
| $\operatorname{PSH}(\Omega)$ | $\Omega$ üzerindeki çoklu alt harmonik fonksiyonlar | @sec:plsh-functions |
| $v_{j \bar k}$ | $\partial_j \bar\partial_k v$ türevi | @sec:plsh-functions |
| $L_v(z; w)$ | $v$'nin $z$ noktasında ve $w$ vektöründeki Levi formu | @sec:plsh-functions |
| $d_\Omega(z)$ | $z$'nin $\Omega$'nın tümleyenine uzaklığı | @sec:plsh-pseudoconvex |
| $\hat K_\Omega^{\mathrm{psh}}$ | $K$'nin $\Omega$ içindeki çoklu alt harmonik örtüsü | @sec:plsh-pseudoconvex |
| $\varphi_t$ | sürekli bir disk ailesi | @sec:plsh-pseudoconvex |
| $\rho$, $\rho_j$ | sınırın bir tanımlayıcı fonksiyonu ve $\partial_j \rho$ | @sec:plsh-levi |
| $s(z)$ | sınıra işaretli uzaklık | @sec:plsh-levi |
| $T_\omega$ | $\omega \subseteq \mathbb{R}^n$ üzerindeki tüp bölge | @sec:plsh-tubes |
| $G_v$ | $G$ üzerindeki $v$ fonksiyonunun Hartogs bölgesi | @sec:plsh-tubes |
