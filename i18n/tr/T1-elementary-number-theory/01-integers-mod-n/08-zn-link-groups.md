---
title: "Bağlantı: tersinir elemanlar bir grup olarak"
source: content/T1-elementary-number-theory/01-integers-mod-n/08-zn-link-groups.md
source_hash: "64c3cd19"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün olgularının grup dilinde kısa bir ifadesi vardır. Bu kısım onu A3'ün okurları için verir. Cildin geri kalanı buna dayanmaz; sonraki her bölüm ihtiyaç duyduğu şeyi denkliklerle ispatlar.

## Bir grup olarak tersinir elemanlar {#sec:zn-units-group link=A3}

@prop:zn-units-closed gereğince $n$ modülünde iki tersinir elemanın çarpımı bir tersinir elemandır, 1 bir tersinir elemandır ve her tersinir elemanın, yine tersinir eleman olan bir tersi vardır. Çarpma birleşmeli ve değişmelidir. Dolayısıyla $(\mathbb{Z}/n\mathbb{Z})^{\times}$ kümesi çarpma işlemiyle $\varphi(n)$ elemanlı bir [[abelian-group|değişmeli grup]] olur; buna $\mathbb{Z}/n\mathbb{Z}$'nin [[group-of-units|tersinir elemanlar grubu]] denir. A3 bu grubu $U(n)$ ile, toplama işlemiyle birlikte $\mathbb{Z}/n\mathbb{Z}$'yi de $\mathbb{Z}/n$ ile gösterir; bu da bir [[group|grup]]tur.

Bölümün birkaç sonucu, gruplarla ilgili genel olguların özel hâlleridir.

- @prop:zn-reduced-scale, $x \mapsto ax$ dönüşümünün grubun elemanlarını permüte ettiğini söyler. Bu her grupta geçerlidir ve bir grup tablosunun her satırının her elemanı birer kez içermesinin nedeni budur.
- Euler teoremi, mertebesi $\varphi(n)$ olan bir gruptaki her $a$ için $a^{\varphi(n)} = 1$ olduğunu söyler. A3'te alt gruplar için Lagrange teoremi, bir [[order-of-element|elemanın mertebesi]]nin grubun mertebesini böldüğünü, dolayısıyla her sonlu $G$ grubu için $g^{|G|} = e$ olduğunu gösterir. @prop:euler-theorem önermesinin ispatı, bunun değişmeli gruplar için ispatıdır.
- @thm:zn-crt-map gereğince $\rho$ dönüşümü tersinir elemanları tersinir eleman ikililerine gönderir ve çarpımları korur. Dolayısıyla $\gcd(m, n) = 1$ ise $\rho$, $(\mathbb{Z}/mn\mathbb{Z})^{\times}$'den $(\mathbb{Z}/m\mathbb{Z})^{\times} \times (\mathbb{Z}/n\mathbb{Z})^{\times}$ çarpım grubuna giden bir [[group-isomorphism|grup izomorfizması]]dır.
- Wilson teoreminin eşleştirme ispatı her sonlu değişmeli grupta işler: bütün elemanların çarpımı, $g^2 = e$ koşulunu sağlayan $g$ elemanlarının çarpımına eşittir. @exr:zn-product-of-units ve @exr:zn-gauss-product alıştırmaları bu çarpımı $(\mathbb{Z}/n\mathbb{Z})^{\times}$ grupları için bulur.

İki ad iki ayrı konu anlamına gelmez. Sayı teorisi tam sayılar hakkında sorular sorar, grup teorisi de bunların yapısını anlatacak sözcükleri sağlar. Bölüm 2, $(\mathbb{Z}/n\mathbb{Z})^{\times}$'in ne zaman bir devirli grup olduğunu, yani ne zaman bir tersinir elemanın kuvvetlerinin bütün tersinir elemanları verdiğini sorar. Cevap, yani ilkel kökler teoremi, aynı anda hem bu grup hem de tam sayılar hakkında bir önermedir.
