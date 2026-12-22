---
title: "Bağlantı: devirli gruplar"
source: content/T1-elementary-number-theory/02-primitive-roots/08-ord-link-groups.md
source_hash: "9964a111"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümün içeriğini A3 okurları için grupların diliyle yeniden anlatır. Sonraki bölümler ona dayanmaz.

## İlkel kökler ve devirli gruplar {#sec:ord-cyclic link=A3}

[[group-of-units|Tersinir elemanlar grubu]] $(\mathbb{Z}/n\mathbb{Z})^{\times}$ içinde, @def:ord-order ile verilen $\operatorname{ord}_n(a)$ mertebesi, $a$ [[order-of-element|elemanının mertebesi]]dir. @prop:ord-divides ise her [[group|grup]] için geçerli bir olgudur: ancak ve ancak $a$'nın mertebesi $m$'yi bölüyorsa $a^m = e$ olur. Bir grupta bir eleman, yani bir üreteç, bütün elemanları kuvvetleri olarak veriyorsa grup devirlidir. Böylece $n$ modülünde bir ilkel kök, $(\mathbb{Z}/n\mathbb{Z})^{\times}$ grubunun bir üretecidir ve @thm:ord-which-n şunu söyler:

> Ancak ve ancak tek sayı olan bir $p$ asalı için $n$; 2, 4, $p^k$ ya da $2p^k$ ise $(\mathbb{Z}/n\mathbb{Z})^{\times}$ grubu devirlidir.

Bölümdeki birkaç sonuç, grup olgularının özel durumlarıdır.

- @prop:ord-order-of-power her grupta geçerlidir: $a$'nın mertebesi $d$ ise $a^k$'nin mertebesi $d/\gcd(k, d)$'dir. Böylece [[group-order|mertebesi]] $m$ olan bir devirli grupta, $m$'nin her $d$ böleni için mertebesi $d$ olan tam $\varphi(d)$ tane eleman vardır ve @thm:ord-sum-phi elemanlarını mertebelerine göre sayar.
- @prop:ord-count-of-order-d ispatında yalnızca iki olgu kullanıldı: grup sonlu ve değişmelidir ve $x^d = 1$ denkleminin grupta en çok $d$ çözümü vardır. Aynı ispat, bir cismin sıfırdan farklı elemanlarının her sonlu alt grubunun devirli olduğunu gösterir. Cebir kitapları @thm:ord-primitive-p teoremini bu yolla ispatlar.
- $g$ bir ilkel kök olduğunda, $\operatorname{ind}_g$ indeksi, çarpmalı $(\mathbb{Z}/n\mathbb{Z})^{\times}$ grubundan toplamalı $\mathbb{Z}/\varphi(n)\mathbb{Z}$ grubuna giden bir [[group-isomorphism|grup izomorfizması]]dır. @prop:ord-index-rules önermesinin içeriği budur. Mertebesi $m$ olan her devirli grup, bu biçimde $\mathbb{Z}/m\mathbb{Z}$ ile izomorftur.
- @prop:ord-two-power gereğince, $k \geq 3$ için $2^k$ modülündeki her tersinir eleman tek bir biçimde $\pm 5^j$ olarak yazılır. Böylece $(\mathbb{Z}/2^k\mathbb{Z})^{\times}$, mertebesi 2 olan bir devirli grupla mertebesi $2^{k-2}$ olan bir devirli grubun çarpımına izomorftur. Çin kalan teoremiyle birlikte, her $n$ için $(\mathbb{Z}/n\mathbb{Z})^{\times}$ devirli grupların çarpımıdır.
- Carmichael fonksiyonu $\lambda_C(n)$ grubun üssüdür: bütün elemanlar için $a^e = 1$ olacak en küçük $e$. Sonlu bir değişmeli grupta @prop:ord-carmichael-formula önermesinin 3. maddesi genel olarak geçerlidir: mertebesi üsse eşit olan bir eleman vardır. Grup ancak ve ancak üssü mertebesine eşitse devirlidir.

Bir $p$ asalı modülündeki tersinir elemanlar karmaşık birim köklere de benzer. $p - 1$ tersinir eleman, $p$ modülünde $x^{p-1} - 1$ polinomunun kökleridir; tıpkı $e^{2\pi i k/m}$ biçimindeki $m$ karmaşık sayının $x^m - 1$ polinomunun kökleri olması gibi. $p$ modülünde bir ilkel kök, kuvvetleri ötekilerin hepsini veren bir ilkel $(p - 1)$. dereceden birim kökün rolünü oynar.
