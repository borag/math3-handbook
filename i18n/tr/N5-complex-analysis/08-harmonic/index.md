---
title: Harmonik fonksiyonlar ve diskte Dirichlet problemi
source: content/N5-complex-analysis/08-harmonic/index.md
source_hash: "cfa0350c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İnce bir metal levhayı disk biçiminde düşünün ve ısıtın. Kenarının bir yayını $1$ sıcaklığında, kenarın geri kalanını $0$ sıcaklığında tutun ve bekleyin. $u$ sıcaklığı durağan bir duruma ulaşır. Durağan durumda her noktanın sıcaklığı, çevresindeki noktaların sıcaklıklarının ortalamasıdır ve $u$ bir [[harmonic-function|harmonik fonksiyon]] olur: diskin içinde $\Delta u = 0$ sağlanır. Sorun, $u$'yu kenardaki değerlerinden bulmaktır. @fig:harm-opening cevabı gösteriyor.

::: figure fig:harm-opening {fig=n5-harm-opening width=0.5}
Kenarın $0 < \theta < 2\pi/3$ yayı $1$ sıcaklığında, kenarın geri kalanı $0$ sıcaklığında tutulduğunda birim diskteki durağan $u$ sıcaklığı. Eğriler $u = 0.1, 0.2, \dots, 0.9$ seviye eğrileridir. Her biri, sıcak yayın iki ucu olan $1$ ve $e^{2\pi i/3}$ noktalarından geçen bir çember yayıdır. Merkezde $u(0) = 1/3$ olur, bu da kenarın sıcak olan kısmının payıdır.
:::

Bu, Dirichlet problemidir: bir bölgede harmonik olan ve sınırda verilen değerleri alan bir fonksiyon bulun. Karmaşık analiz bu problemi disk için çözer. Nedeni, düzlemdeki harmonik fonksiyonların holomorf fonksiyonların gerçek kısımları olmasıdır. İlk kısım bunu basit bağlantılı bölgelerde ispatlar ve delinmiş düzlemde $\log |z|$ için bunun sağlanmadığını gösterir.

Cauchy integral formülünden ortalama değer özelliğini elde ederiz: bir diskin merkezindeki değer, kenarındaki değerlerin ortalamasıdır. Maksimum ilkesi bundan çıkar ve çözümün tekliği de onunla gelir. Ortalama değer formülünün, diskin her noktası için ağırlıklı bir biçimi vardır. Ağırlık Poisson çekirdeğidir ve bu ağırlıklı formül Poisson integralidir. Bu formül, kenar üzerindeki her sürekli fonksiyon için diskte Dirichlet probleminin çözümünü verir.

Son üç kısım sonuçlar çıkarır. Harnack eşitsizliği, bir diskte pozitif bir harmonik fonksiyonu merkezdeki değeriyle sınırlar. Ortalama değer özelliğine sahip sürekli bir fonksiyon harmoniktir ve bu, Schwarz yansıma ilkesine götürür. Son kısım fiziğe döner: sıcaklıklar, elektrik potansiyelleri ve bir diskin çevresindeki bir akışkanın akışı.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir harmonik fonksiyonun harmonik eşleniğini bulmak ve ne zaman var olduğunu söylemek;
- Dirichlet problemi için tekliği ispatlamak üzere ortalama değer özelliğini ve maksimum ilkesini kullanmak;
- diskte Dirichlet problemini Poisson integraliyle çözmek ve gerçek kısmından bir holomorf fonksiyon bulmak;
- Harnack eşitsizliğini ve yansıma ilkesini kullanmak;
- bir düzlem akışını karmaşık potansiyelle tanımlamak;
- Poisson integralini yamuk kuralıyla hesaplamak ve bir ızgara üzerindeki gevşetme ile karşılaştırmak.

## Ön koşullar

N2'den [[laplacian]] ve harmonik fonksiyonlar (@def:harmonic) ile kutupsal koordinatlarda Laplace operatörü (@eq:hder-polar-laplacian) gerekir. N3'ten, sürekli periyodik bir fonksiyonun trigonometrik polinomların düzgün limiti olduğu bilgisi (@cor:sw-trigonometric) gerekir. Bölüm 1'den [[cauchy-riemann-equations]] (@thm:hol-cr-sufficient, @cor:hol-harmonic-parts) gerekir. Bölüm 3'ten bir [[simply-connected-region]] üzerinde ilkeller (@thm:cint-simply-connected) ve çemberler üzerindeki integraller (@prop:cint-circle-powers) gerekir. Bölüm 4'ten [[cauchy-integral-formula]], Taylor katsayıları (@eq:cif-coefficients), holomorf parametreli integraller (@prop:cif-integral-holomorphic) ve [[identity-theorem]] gerekir.
