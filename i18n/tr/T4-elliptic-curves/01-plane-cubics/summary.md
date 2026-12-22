---
title: Özet
source: content/T4-elliptic-curves/01-plane-cubics/summary.md
source_hash: "1f78d6da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir kübiğin iki rasyonel noktasından geçen bir doğru, kübiği üçüncü bir noktada keser. $y^2 = x^3 - 2$ eğrisinin $(3, 5)$ noktasındaki teğeti $(129/100, 383/1000)$ noktasını verir (@prop:cubc-fermat-tangent).
- $\mathbb{P}^2(K)$ projektif düzlemi, $K^3$ uzayının orijininden geçen doğruların kümesidir (@def:cubc-projective-plane). $\mathbb{P}^2(\mathbb{F}_2)$ düzleminde yedi nokta ve yedi doğru vardır (@prop:cubc-fp-plane). Bir eğri homojen bir polinomla verilir (@def:cubc-projective-curve). Bir Weierstrass kübiğinin sonsuzda tek bir $O$ noktası vardır (@ex:cubc-weierstrass-infinity).
- Derecesi $d$ olan bir eğrinin içinde bulunmayan bir doğru, eğriyi katlılıklarıyla sayıldığında en çok $d$ noktada keser (@def:cubc-multiplicity). Cebirsel kapalı bir cisim üzerinde ise tam $d$ noktada keser (@thm:cubc-line-cubic). Tekil olmayan bir $R$ noktasındaki teğet $F_X(R)X + F_Y(R)Y + F_Z(R)Z = 0$ doğrusudur (@lem:cubc-taylor). Teğetin eğriyi üç kez kestiği noktaya büküm denir (@def:cubc-flex) ve $O$ da bir bükümdür (@ex:cubc-o-flex). Bir konik, derecesi $d$ olan bir eğriyi $2d$ noktada keser (@prop:cubc-bezout-conic). Bu, Bézout teoreminin $e = 2$ durumudur (@rem:cubc-bezout).
- Gradyanın sıfır olduğu noktaya tekil nokta denir (@def:cubc-singular). Haritada bu, $f = f_x = f_y = 0$ ile test edilir (@thm:cubc-singular-test). Kübik üç noktadaş doğrudan oluşmuyorsa tekil nokta bir düğüm ya da bir sivri noktadır (@def:cubc-node-cusp) ve ikisi de parametrelenir (@prop:cubc-node-cusp). $2 \neq 0$ iken $y^2 = f(x)$ eğrisi ancak ve ancak $\Delta(f) \neq 0$ ise tekil olmayan bir eğridir (@prop:cubc-weierstrass-smooth). Karakteristik 2'de bu doğru değildir (@pit:cubc-char-two).
- Tekil olmayan bir kübik hiçbir doğru içermez (@lem:cubc-no-line). Kural, $P * Q$ noktasını ve $P + Q = O * (P * Q)$ toplamını verir (@def:cubc-chord-tangent). $P$ ve $Q$ rasyonel ise bu noktalar da rasyoneldir (@thm:cubc-rational-third). Formüller @sec:cubc-chord-tangent ve @alg:cubc-third içindedir.
- $y^2 = x^3 - x$ eğrisinin rasyonel noktaları $O$, $(0, 0)$ ve $(\pm 1, 0)$ noktalarıdır (@prop:cubc-e3-points). Bu yüzden eğrinin rasyonel bir parametrelenmesi yoktur (@thm:cubc-not-rational) ve fonksiyon cismi saf aşkın değildir (@cor:cubc-function-field).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{P}^2(K)$ | $K$ cismi üzerinde projektif düzlem | @sec:cubc-projective |
| $\mathbb{P}^1(K)$ | $K$ cismi üzerinde projektif doğru | @sec:cubc-projective |
| $[x : y : z]$ | $(x, y, z)$ vektörünün gerdiği projektif düzlem noktası | @sec:cubc-projective |
| $C(L)$ | $C$ eğrisinin koordinatları $L$ cisminde olan noktaları | @sec:cubc-projective |
| $O$ | Bir Weierstrass kübiğinin sonsuzdaki $[0 : 1 : 0]$ noktası | @sec:cubc-projective |
| $I_R(C, L)$ | $C$ eğrisi ile $L$ doğrusunun $R$ noktasındaki kesişim katlılığı | @sec:cubc-intersection |
| $\nabla F$ | Homojen bir polinomun $(F_X, F_Y, F_Z)$ gradyanı | @sec:cubc-intersection |
| $P * Q$ | Bir kübik üzerinde $P$ ve $Q$ noktalarından geçen doğrunun üçüncü noktası | @sec:cubc-chord-tangent |
| $P + Q$ | Bir Weierstrass kübiğinin iki noktasının $O * (P * Q)$ toplamı | @sec:cubc-chord-tangent |
