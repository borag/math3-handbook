---
title: Özet
source: content/A5-galois-theory/01-field-extensions/summary.md
source_hash: "0273a4f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $L/K$ cisim genişlemesi, bir $K$ alt cismi olan bir $L$ cismidir (@def:fext-extension). O zaman $L$, $K$ üzerinde bir vektör uzayıdır ve boyutu $[L : K]$ derecesidir. Derece sonluysa genişleme sonludur. Ara cisimler ara cisimler kafesini oluşturur; $\mathbb{Q}(\sqrt 2, \sqrt 3)$ genişlemesinin beş ara cismi vardır.
- $K(S)$, $L$ içinde $K$'yi ve $S$'yi içeren en küçük alt cisimdir (@def:fext-adjoin). $S$ tek bir eleman olduğunda genişleme basittir. $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$ eşitliği geçerlidir (@prop:fext-sqrt2-sqrt3).
- Bir $\alpha$ elemanı, $K$ üzerinde sıfırdan farklı bir polinomun kökü olduğunda $K$ üzerinde cebirseldir, aksi hâlde aşkındır (@def:fext-algebraic). Minimal polinomu $m_\alpha$, $f \mapsto f(\alpha)$ dönüşümünün çekirdeğinin monik üretecidir ve indirgenemezdir.
- $K(\alpha) \cong K[x]/(m_\alpha)$ olur ve $1, \alpha, \dots, \alpha^{n-1}$ bir tabandır. Buna göre $[K(\alpha) : K] = \deg m_\alpha$ eşitliği geçerlidir (@thm:fext-simple-structure, @thm:fext-degree-minpoly). $\alpha$ aşkın ise $K(\alpha)$, rasyonel fonksiyonlar cisminin bir kopyasıdır.
- $K(\alpha)$ içindeki çarpımlar $m_\alpha$ modülünde alınan çarpımlardır ve terslerini genişletilmiş Öklid algoritması verir: $1/(1 + \sqrt[3]{2} + \sqrt[3]{4}) = \sqrt[3]{2} - 1$.
- $\alpha$ ile çarpma, minimal polinomu $m_\alpha$ olan bir doğrusal dönüşümdür. $K(\alpha)$ üzerinde bu dönüşümün matrisi $m_\alpha$'nın eşlik matrisidir. Determinantı ve izi, cisim normu ve cisim izidir (@def:fext-norm-trace). Norm çarpımsaldır ve $N(1 + \sqrt[3]{2}) = 3$ olur.
- $[L : K] = [L : E][E : K]$ kule yasası, derecelerin birbirini bölmesini sağlar. Bu yüzden $[\mathbb{Q}(\sqrt[3]{2}, \omega) : \mathbb{Q}] = 6$ olur ve $\sqrt 2 + \sqrt[3]{3}$ elemanının derecesi 6'dır. $EF$ bileşik cismi için $[EF : F] \le [E : K]$ olur ve bu dereceler aralarında asal olduğunda $[EF : K] = [E : K][F : K]$ eşitliği geçerlidir (@prop:fext-compositum-degree).
- Sonlu her genişleme cebirseldir (@thm:fext-finite-algebraic). Minimal polinom, kuvvetler arasındaki ilk doğrusal bağımlılıktır. Cebirsel elemanlar bir alt cisim oluşturur (@thm:fext-algebraic-subfield). Bu yüzden cebirsel sayılar, $\mathbb{Q}$ üzerinde cebirsel ama sonlu olmayan bir $\overline{\mathbb{Q}}$ cismi oluşturur. Cebirsel üzerinde cebirsel olan eleman cebirseldir (@thm:fext-algebraic-tower).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L/K$ | bir cisim genişlemesi: bir $K$ alt cismi olan bir $L$ cismi | @sec:fext-extensions |
| $[L : K]$ | $L$'nin $K$ üzerindeki derecesi, $L$'nin $K$ üzerinde bir uzay olarak boyutu | @sec:fext-extensions |
| $K(S)$, $K(\alpha)$ | $L$ içinde $K$'yi ve $S$'yi ya da $K$'yi ve $\alpha$'yı içeren en küçük alt cisim | @sec:fext-adjoin |
| $m_\alpha$, $m_{\alpha, K}$ | bir $\alpha$ elemanının $K$ üzerindeki minimal polinomu | @sec:fext-algebraic |
| $\mu_\beta$ | $L$'nin $K$ üzerindeki $x \mapsto \beta x$ doğrusal dönüşümü | @sec:fext-compute |
| $N_{L/K}(\beta)$ | $\beta$'nın cisim normu, $\beta$ ile çarpmanın determinantı | @sec:fext-compute |
| $\operatorname{Tr}_{L/K}(\beta)$ | $\beta$'nın cisim izi, $\beta$ ile çarpmanın izi | @sec:fext-compute |
| $EF$ | bir cismin iki alt cismi $E$ ve $F$'nin bileşik cismi | @sec:fext-tower |
| $\overline{\mathbb{Q}}$ | $\mathbb{C}$ içindeki cebirsel sayılar cismi | @sec:fext-finite-algebraic |
