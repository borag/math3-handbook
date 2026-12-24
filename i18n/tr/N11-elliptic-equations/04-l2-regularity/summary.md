---
title: "Özet"
source: content/N11-elliptic-equations/04-l2-regularity/summary.md
source_hash: "652cce2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $u \in H_0^2(U)$ için $|D^2 u|^2$ ve $(\Delta u)^2$'nin integralleri eşittir (@eq:edq-identity). Düzenlilik teorisi bu sınırı, başlangıçta yalnızca bir türevi olan zayıf çözümlere genişletir.
- $1 < p < \infty$ için, bir fonksiyonun fark bölümlerinin normları bütün $V \Subset U$'lar üzerinde en çok $K$ ise fonksiyonun, normu en çok $K$ olan bir $\partial_k u \in L^p(U)$ zayıf türevi vardır (@prop:edq-quotients). $p = 1$ için bu yanlıştır (@ex:edq-step).
- $f = 0$ ise bir çözümün $B_\rho$'daki enerjisi en çok $\frac{C}{(R - \rho)^2}$ çarpı $u^2$'nin $B_R$ üzerindeki integralidir (@prop:edq-caccioppoli).
- $A$ Lipschitz ve $f \in L^2(U)$ ise bir zayıf çözüm her $V \Subset U$ için $H^2(V)$'dedir (@thm:edq-interior). $-D_k^{-h}(\zeta^2 D_k^h u)$ ile test edin. Sıçraması olan bir katsayı için bu yanlıştır (@ex:edq-jump).
- Tümevarımla, $f \in H^k$ ve pürüzsüz katsayılar $U$'nun içinde $u \in H^{k+2}$ verir ve pürüzsüz veriler pürüzsüz bir çözüm verir (@thm:edq-interior-smooth).
- $C^2$ sınıfından bir sınıra kadar, aynısı $u \in H_0^1(U)$ için doğrudur (@thm:edq-boundary). Sınırı düzleştirin, onun boyunca fark bölümlerini kullanın ve son türevi denklemden alın (@lem:edq-half-ball).
- Pürüzsüz bir bölge ve pürüzsüz veriler için zayıf çözüm, N9'un klasik çözümüdür (@cor:edq-classical).
- Açısı $\omega$ olan bir dilimde $r^{\pi/\omega} \sin \frac{\pi\theta}{\omega}$ fonksiyonu harmoniktir ve kenarlar üzerinde $0$'dır. Ancak ve ancak $\omega \le \pi$ ise $H^2$'dedir (@prop:edq-corner).
- Her sınırlı dışbükey bölgede, $\Delta u \in L^2(U)$ olan $u \in H_0^1(U)$ için $\lVert D^2 u \rVert \le \lVert \Delta u \rVert$'dur (@thm:edq-convex). Nedeni, @lem:edq-curvature içindeki eğriliğin işaretidir.
- Dışbükey bir çokgende doğrusal sonlu elemanların mertebesi enerji normunda $h$, $L^2$'de $h^2$'dir (@thm:edq-l2-error). L biçimli bölgede mertebeler $\frac23$ ve $\frac43$'tür ve kademeli bir ağ onları onarır (@ex:edq-rates).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D_k^h u$ | bir fonksiyonun $k$ yönünde, $h$ adımlı fark bölümü | @sec:edq-quotients |
| $\Phi$ | sınırı, noktalarından birinin yakınında düzleştiren dönüşüm | @sec:edq-boundary |
| $S_\omega$ | açısı $\omega$ ve yarıçapı 1 olan dilim, $S_{\omega}$ olarak | @sec:edq-corners |
| $s$ | bir dilimin $r^\alpha \sin(\alpha\theta)$ köşe fonksiyonu | @sec:edq-corners |
| $\alpha$ | açısı $\omega$ olan bir dilimde köşe fonksiyonunun $\pi/\omega$ üssü | @sec:edq-corners |
| $H$ | sınırın, noktalarından birindeki eğriliklerinin toplamı | @sec:edq-corners |
