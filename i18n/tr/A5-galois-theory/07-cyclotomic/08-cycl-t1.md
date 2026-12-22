---
title: T1'de Gauss toplamları ve karşılıklılık
source: content/A5-galois-theory/07-cyclotomic/08-cycl-t1.md
source_hash: "28b2a0bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## T1'de Gauss toplamları ve karşılıklılık {#sec:cycl-link-t1 link=T1}

Bu kısım bölümü sayı teorisi cildine bağlar ve kitabın geri kalanı ona bağlı değildir. T1, Bölüm 4, [[quadratic-reciprocity|karesel karşılıklılık yasasını]] (@thm:rcp-reciprocity) bir [[gauss-sum|Gauss toplamı]] (@def:rcp-gauss-sum) ile ispatlar. Bu bölümden bakıldığında, bu ispat $\mathbb{Q}(\zeta_p)$ cisminde yapılan bir hesaptır.

Tek sayı olan bir $p$ asalı için T1'deki [[legendre-symbol|Legendre sembolü]] $\left(\frac{a}{p}\right)$, @sec:cycl-quadratic kısmındaki $\chi$ homomorfizmasıdır. Dolayısıyla $g = \sum_a \left(\frac{a}{p}\right)\zeta_p^a$ Gauss toplamı, @prop:cycl-quadratic-subfield önermesindeki $\tau = \eta_0 - \eta_1$ sayısıdır. T1, $g^2 = \left(\frac{-1}{p}\right)p$ eşitliğini (@thm:rcp-gauss-sum-square) $x^p - 1$ modülünde polinomlarla ispatlar. Burada aynı özdeşlik, $\mathbb{Q}(\sqrt{p^*})$ cisminin $\mathbb{Q}(\zeta_p)$ cisminin kuadratik alt cismi olduğunu söyler.

Karşılıklılık, sonra $p$'den farklı, tek sayı olan bir $q$ asalını $\tau$'ya uygulamanın iki yolunu karşılaştırır. @thm:cycl-galois-group teoremindeki $\sigma_q$ otomorfizması şunu verir:
$$ \sigma_q(\tau) = \sum_a \chi(a)\zeta^{qa} = \chi(q)\sum_a \chi(qa)\zeta^{qa} = \chi(q)\tau . $$
Yani $\sigma_q$, $\sqrt{p^*}$ sayısını ancak ve ancak $q$, $p$ modülünde bir kare ise sabit bırakır. Öte yandan $q$. kuvvetini almak, $q$ modülünde Frobenius dönüşümüdür. T1 bunu $G(x)^q \equiv G(x^q) \pmod q$ diye yazar (@prop:rcp-frobenius-sum). Bu da $\mathbb{Z}[\zeta]$ içinde $q$ modülünde $\tau^q \equiv \sigma_q(\tau)$ demektir. Ayrıca $\tau^q = \tau(p^*)^{(q-1)/2}$ ve Euler ölçütü (@thm:qres-euler-criterion) $(p^*)^{(q-1)/2} \equiv \left(\frac{p^*}{q}\right) \pmod q$ verir. Karşılaştırır ve $\tau$'yu sadeleştirirsek (bu sayı $q$ modülünde tersinirdir, çünkü $\tau^2 = p^*$ sayısı $q$ ile aralarında asaldır) şunu elde ederiz:
$$ \left(\frac{q}{p}\right) = \left(\frac{p^*}{q}\right) , $$
bu da tek satırda karesel karşılıklılıktır. Bu bölümün diliyle: $q$'nun Frobenius elemanı olan $\sigma_q$ otomorfizması, $\sqrt{p^*}$ sayısını ancak ve ancak $p^*$, $q$ modülünde bir kare ise, yani $x^2 - p^*$ polinomu $q$ modülünde parçalanıyorsa sabit bırakır.

T1 ayrıca [[cyclotomic-polynomial|siklotomik polinomu]] (@def:cheb-cyclotomic) tanımlar ve $\equiv 1 \pmod n$ olan sonsuz çoklukta asal bulunduğunu ispatlar (@thm:cheb-primes-one-mod-n). Bu ispat, @prop:cycl-primes-1-mod-n önermesinin ispatıdır. T1'de $a$ sayısının $q$ modülündeki mertebesi, [[multiplicative-order|çarpımsal mertebedir]]. @prop:cycl-primes-1-mod-n önermesinin 1. maddesinin ispatı, $a$ sayısının, $\Phi_n(a)$ sayısının $n$'yi bölmeyen bir $q$ asal çarpanı modülünde $n$ mertebesine sahip olduğunu gösterir.
