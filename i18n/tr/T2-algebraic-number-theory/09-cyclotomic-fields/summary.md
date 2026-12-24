---
title: "Özet"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/summary.md
source_hash: "4a6dae68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Tek sayı olan $p$ için $x^p + y^p$ sayısı, $p$ tane $x + \zeta^i y$ çarpanının çarpımıdır (@eq:cyfd-factor).
- Her $n$ için $\mathbb{Q}(\zeta_n)$'nin tam sayılar halkası $\mathbb{Z}[\zeta_n]$'dir (@thm:cyfd-integers). @eq:cyfd-discriminant diskriminantı verir ve $n \not\equiv 2 \pmod 4$ için dallanan asallar $n$'yi bölen asallardır (@cor:cyfd-ramified).
- $p \nmid m$ ile $n = p^am$ için $p$ asalının $e$'si $\varphi(p^a)$'dır ve $f$, $p$'nin $m$ modülündeki mertebesidir (@prop:cyfd-splitting). Bir alt cisimde bir bölüm grubunda hesap yapılır (@prop:cyfd-subfield).
- $\mathbb{Z}[\zeta_p]$'nin her birimi, $\zeta_p$'nin bir kuvveti ile gerçek bir birimin çarpımıdır (@lem:cyfd-kummer-units).
- $\mathbb{Q}(\zeta_p)$'nin sınıf grubunun mertebesi $p$ olan bir elemanı yoksa $p$ asalı düzenlidir (@def:cyfd-regular). O zaman $p$-inci kuvveti esas olan bir ideal esastır (@lem:cyfd-regular).
- $\mathbb{Z}[\zeta_3]$ ve $\mathbb{Z}[\zeta_5]$ Öklid bölgeleridir (@prop:cyfd-euclidean). $\mathbb{Z}[\zeta_{23}]$'te tek türlü çarpanlama geçerli değildir (@prop:cyfd-twenty-three).
- $p$ düzenli ise $x^p + y^p = z^p$ denkleminin $p \nmid xyz$ olan hiçbir çözümü yoktur (@thm:cyfd-first-case).
- Bir $u$ birimiyle $x^3 + y^3 = uz^3$ denkleminin $\mathbb{Z}[\zeta_3]$'te $xyz \neq 0$ olan hiçbir çözümü yoktur (@thm:cyfd-three).
- İspatsız ifade edildi: $p$ ancak ve ancak $B_2, \dots, B_{p-3}$ sayılarının hiçbirinin payını bölmüyorsa düzenlidir (@thm:cyfd-criterion). Düzenli $p$ için ikinci durum da doğrudur (@thm:cyfd-regular-flt).
- $p \equiv 1 \pmod 3$ için $x^3 + y^3 = 1$ eğrisinin $\mathbb{F}_p$ üzerinde $p - 2 + A$ noktası vardır; burada $4p = A^2 + 27B^2$ ve $A \equiv 1 \pmod 3$'tür (@thm:cyfd-cubic-count).
- Stickelberger teoremi, her $p$ için eşlenik ideallerin esas olan çarpımlarını verir (@thm:cyfd-stickelberger, ifade edildi).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\zeta_n$, $\zeta$ | $e^{2\pi i/n}$ birim kökü ve metnin tek sayı olan $p$ asalı için $\zeta_p$ | @sec:cyfd-opening |
| $\lambda$ | $p$'nin üstündeki $1 - \zeta$ asal elemanı | @sec:cyfd-integers |
| $\sigma_a$ | $\zeta_n \mapsto \zeta_n^a$ otomorfizması | @sec:cyfd-splitting |
| $\omega$ | $\zeta_3$ birim kökü | @sec:cyfd-exponent-three |
| $B_k$ | indisi $k$ olan Bernoulli sayısı | @sec:cyfd-criterion |
| $\chi_0$ | $\mathbb{F}_p^\times$'in aşikâr karakteri | @sec:cyfd-jacobi |
| $g(\chi)$ | bir $\chi$ karakterinin Gauss toplamı | @sec:cyfd-jacobi |
| $J(\chi, \psi)$ | $\chi$ ve $\psi$'nin Jacobi toplamı | @sec:cyfd-jacobi |
| $C_i$ | üzerlerinde $\sigma_a$'nın $a^i$ ile çarpma olduğu, mertebesi $1$ ya da $p$ olan sınıflar | @sec:cyfd-after |
