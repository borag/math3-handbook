---
title: "Özet"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/summary.md
source_hash: "0cdcc93c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L$'nin Legendre dönüşümü bir $v$ hızını $p = \partial L/\partial v$ kovektörüne gönderir (@def:hmec-legendre-map). $L$ düzenli olduğunda bir yerel difeomorfizma, $L$ hiperdüzenli olduğunda bir $TQ \to T^*Q$ difeomorfizmasıdır (@def:hmec-hyperregular). Bir doğal sistem için $p = Wv$'dir ve sistem hiperdüzenlidir (@prop:hmec-natural-legendre).
- Doğrusal fonksiyonlardan daha hızlı büyüyen, kesin dışbükey bir fonksiyonun Legendre dönüşümünün gradyanı ters gradyandır ve onun dönüşümü ilk fonksiyondur (@prop:hmec-legendre-involution). Newton yönteminin güvenli olması için çözümün etrafında bir aralık gerekir (@alg:hmec-legendre).
- $H = p \cdot v - L$ ile Lagrange denklemleri $q' = \partial H/\partial p$ ve $p' = -\partial H/\partial q$ olur (@thm:hmec-hamilton-equations). Bir doğal sistem için $H = T + U$'dur. $H$ fonksiyonu, $t$'yi içermiyorsa sabittir.
- Denklemler $\omega = -d\lambda$ ile $i_{X_H}\omega = dH$ der, dolayısıyla bütün doğal haritalarda tek bir biçimleri vardır (@prop:hmec-coordinates). Alan formuyla küre de bir faz uzayıdır (@prop:hmec-sphere).
- Hareketler $\omega$'yı ve faz uzayının hacmini, $H$ $t$'ye bağlı olduğunda da, korur (@thm:hmec-liouville). $-cp$ sürtünmesi hacmi $e^{-nct}$ çarpanıyla küçültür (@prop:hmec-damped).
- Bir dönüşümün koruduğu sınırlı bir bölgede, dönüşüm hacmi koruyorsa, her açık kümede sonsuz kez geri gelen durumlar vardır (@thm:hmec-poincare-recurrence). Teorem işe yarar bir süre vermez.
- Bir yükün kanonik momentumu $m\mathbf{v} + e\mathbf{A}$'dır. $\mathbf{A}$'nın bir gradyan kadar değişmesi $p$'yi değiştirir ve hiçbir hareketi değiştirmez (@prop:hmec-magnetic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{F}L$ | $TQ \to T^*Q$ Legendre dönüşümü | @sec:hmec-opening |
| $p = (p_i)$ | eşlenik momentum, bir kovektör | @sec:hmec-opening |
| $W$ | $L$'nin $v$'ye göre ikinci türevlerinin matrisi | @sec:hmec-opening |
| $f$, $g$ | dışbükey bir fonksiyon ve onun Legendre dönüşümü | @sec:hmec-legendre |
| $H$ | Hamilton fonksiyonu | @sec:hmec-equations |
| $J$ | $\mathbf{x}' = J\nabla H$ olan matris | @sec:hmec-equations |
| $\nu$, $\ell$ | bir sarkacın küçük salınımlarının açısal frekansı ve uzunluğu | @sec:hmec-equations |
| $\lambda$, $\omega$ | totolojik 1-form ve $\omega = -d\lambda$ | @sec:hmec-symplectic |
| $X_H$ | Hamilton vektör alanı | @sec:hmec-symplectic |
| $\Phi_{t,s}$, $P_{t,s}$ | durumları $s$ anından $t$ anına götüren dönüşüm ve tanımlı olduğu durumların açık kümesi | @sec:hmec-liouville |
| $\Phi_t$ | $H$ $t$'ye bağlı olmadığında akış | @sec:hmec-liouville |
| $\operatorname{vol}$ | Liouville hacmi | @sec:hmec-liouville |
| $c$ | sönüm sabiti | @sec:hmec-liouville |
| $\Phi$, $V$, $K$ | hacmi koruyan bir dönüşüm, bir kutunun hacmi, bir küp ya da bir yuvar | @sec:hmec-recurrence |
| $U_M$ | $M$ açısal momentumu için etkin potansiyel enerji | @sec:hmec-examples |
| $\mathbf{A}$, $\phi$, $e$, $\chi$ | potansiyeller, yük ve onları değiştiren fonksiyon | @sec:hmec-examples |
