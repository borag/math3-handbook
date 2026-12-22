---
title: "Özet"
source: content/P4-stochastic-processes/13-donsker/summary.md
source_hash: "acff2512"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $C[0, 1]$ üzerindeki dağılımlar, ancak ve ancak başlangıç değerleri sıkıysa ve dağılımların düzgün küçük bir modülü varsa sıkıdır (@thm:dnsk-tightness). Sıkılık ile yakınsak sonlu boyutlu dağılımlar birlikte zayıf yakınsaklığı verir (@prop:dnsk-fdd-tight). İkinci koşul, birincisi olmadan yetmez (@ex:dnsk-tent).
- Ortalaması $0$ ve varyansı $(0, \infty)$'da olan bağımsız ve aynı dağılımlı adımlar için ölçeklenmiş yürüyüş, $C[0, 1]$ üzerinde dağılımda Brown hareketine yakınsar (@thm:dnsk-donsker). İspat, bir bloğun maksimumu için $o(L^{-2})$ olan bir sınıra ihtiyaç duyar (@lem:dnsk-maximal).
- $h$ Borel ise ve $B$'de hemen hemen kesin olarak sürekliyse $h(\widetilde{W}_n) \Rightarrow h(B)$ olur (@cor:dnsk-functionals).
- Yürüyüşün ölçeklenmiş maksimumu dağılımda $\lvert B_1 \rvert$'e yakınsar (@prop:dnsk-maximum). Zamanın $0$'ın üstünde geçen kısmı ve son sıfırın zamanı dağılımda arksinüs yasasına yakınsar (@prop:dnsk-arcsine).
- Ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olan her dağılım, rastgele bir aralıktan $\tau$ çıkış zamanı için $B_\tau$'nun dağılımıdır ve $\mathbb{E}[\tau] = \sigma^2$'dir (@thm:dnsk-skorokhod-embedding).
- Gömülmüş yürüyüş kendi Brown yoluna yakındır. Bu, Donsker teoremini yeniden ispatlar (@prop:dnsk-donsker-embedding).
- Aynı adımlar için hemen hemen kesin olarak $\limsup S_n / (\sigma \sqrt{2n \log \log n}) = 1$ ve $\liminf = -1$ olur (@thm:dnsk-hartman-wintner).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\xi_k$, $S_k$ | adımlar ve yürüyüş | @sec:dnsk-opening |
| $\widetilde{W}_n$ | ölçeklenmiş yürüyüş, $C[0, 1]$'in rastgele bir elemanı | @sec:dnsk-opening |
| $E$ | ortalaması $1$ olan üstel bir değişken | @sec:dnsk-opening |
| $h$ | $C[0, 1]$ üzerinde gerçek bir fonksiyonel | @sec:dnsk-space |
| $A(x)$, $g(x)$ | bir $x$ yolunun $0$'ın üstünde geçirdiği zaman ve son sıfırı | @sec:dnsk-space |
| $\omega_x(\delta)$ | $x$ yolunun süreklilik modülü | @sec:dnsk-tightness |
| $u_{2k}$ | basit yürüyüşün $2k$ anında $0$'da olma olasılığı | @sec:dnsk-uses |
| $N_n$, $L_n$ | $S_1, \ldots, S_n$ arasındaki pozitif değerlerin sayısı ve $0$'a değen ya da onu kesen son adım | @sec:dnsk-uses |
| $(U, V)$, $\tau$ | rastgele düzeyler ve $(U, V)$'den çıkış zamanı | @sec:dnsk-skorokhod |
| $B^{(n)}$ | $B_{nt} / \sqrt n$ Brown hareketi | @sec:dnsk-skorokhod |
| $\psi(t)$ | $\sqrt{2 t \log \log t}$ | @sec:dnsk-lil |

Bir adımın varyansı $\sigma^2$'dir. $h$'nin sürekli olmadığı yolların $D_h$ kümesi @sec:dnsk-space kısmında tanımlanır.
