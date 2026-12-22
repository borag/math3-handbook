---
title: "A5'teki karakterler"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/08-chor-link-a5.md
source_hash: "598959c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## A5'teki karakterler {#sec:chor-a5-link link=A5}

Bu kısım bölümü A5 kitabına bağlar; kitabın geri kalanı buna dayanmaz.

A5, Bölüm 6, bir gruptan bir cismin sıfırdan farklı elemanlarına giden bir $\lambda: G \to F^{\times}$ homomorfizmasına $G$'nin bir karakteri der. Sonlu bir grup ve $F = \mathbb{C}$ için bunlar @def:rgal-linear-character tanımındaki doğrusal karakterlerdir, yani bu bölümün anlamında derecesi $1$ olan karakterlerdir. @thm:rgal-abelian-degree-one gereğince bunlar değişmeli grupların indirgenemez karakterleridir. Daha yüksek dereceli karakterler homomorfizma değildir; Frobenius yeni fonksiyonlar için eski adı korudu.

A5, karakterlerin bağımsızlığını (Dedekind, Artin) ispatlar: farklı $\lambda_1, \dots, \lambda_k: G \to F^{\times}$ homomorfizmaları $G$ üzerinde fonksiyonlar olarak doğrusal bağımsızdır. İspat şöyledir. Bağımlı olduklarını varsayalım. Aşikâr olmayan bağıntılar arasından sıfırdan farklı katsayı sayısı en az olan birini seçelim ve $\lambda_i$'leri, bu bağıntı bütün $c_i \ne 0$ olmak üzere $\sum_{i \le r} c_i\lambda_i = 0$ olacak biçimde numaralayalım. O zaman $r \ge 2$'dir, çünkü $\lambda_1(1) = 1$'dir. $\lambda_1(h) \ne \lambda_2(h)$ olan bir $h$ seçelim. Bağıntıyı $hg$'de hesaplayalım ve bundan, bağıntının $g$'deki hâlinin $\lambda_1(h)$ katını çıkaralım. Bu, her $g$ için $\sum_{2 \le i \le r}c_i(\lambda_i(h) - \lambda_1(h))\lambda_i(g) = 0$ verir. Bu daha kısa bir bağıntıdır ve $\lambda_2$'nin katsayısı $0$ değildir; bu bir çelişkidir.

$\mathbb{C}$ üzerinde sonlu bir grup için @thm:chor-orthogonality ikinci bir ispat verir: farklı doğrusal karakterler farklı indirgenemez karakterlerdir, dolayısıyla ortonormaldir. Birinci ispat sonluluk gerektirmez ve her cisim üzerinde çalışır; A5'in cisim otomorfizmaları için buna ihtiyacı vardır. İkinci ispat daha fazlasını verir: homomorfizma olmayan, daha yüksek dereceli karakterlere de genişler.

Karakterler bir determinanttan doğdu. Dedekind her $g \in G$ için bir $x_g$ değişkeni aldı ve $\det(x_{gh^{-1}})_{g, h}$ grup determinantını oluşturdu. Değişmeli bir grup için bu, $\lambda$ doğrusal karakterleri üzerinden $\sum_g \lambda(g)x_g$ doğrusal formlarının çarpımıdır. $S_3$ için doğrusal formlara ayrılmayan çarpanlar buldu ve 1896'da problemi Frobenius'a iletti. @exr:chor-group-determinant, Frobenius'un cevabını izler: her indirgenemez temsil, derecesi kadar kuvveti alınmış bir çarpan verir.

$C_2 = \{1, s\}$ için grup determinantı şudur:
$$ \det\begin{pmatrix} x_1 & x_s \\ x_s & x_1 \end{pmatrix} = x_1^2 - x_s^2 = (x_1 + x_s)(x_1 - x_s), $$
her doğrusal karakter için bir çarpan. $C_3 = \{1, r, r^2\}$ için matris bir dairesel matristir ve $x_1^3 + x_r^3 + x_{r^2}^3 - 3x_1x_rx_{r^2}$ determinantı, $\lambda(r) = 1, \omega, \omega^2$ olmak üzere üç $x_1 + \lambda(r)x_r + \lambda(r)^2x_{r^2}$ formunun çarpımıdır. $S_3$ için determinantın derecesi $6$'dır. @exr:chor-group-determinant alıştırmasına göre bu determinant, $1$ ve $\operatorname{sgn}$'den gelen iki doğrusal form ile düzlemden gelen, derecesi $2$ olan bir formun karesinin çarpımıdır.
