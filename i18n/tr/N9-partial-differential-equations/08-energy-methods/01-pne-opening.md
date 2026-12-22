---
title: "Tek bir özdeşlik"
source: content/N9-partial-differential-equations/08-energy-methods/01-pne-opening.md
source_hash: "f51aac6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çarpma ve kısmi integrasyon

$w$, $\bar U \times [0, T]$ üzerinde $C^2$ sınıfından olsun. Çarpım kuralı $\operatorname{div}(w \nabla w) = w \, \Delta w + |\nabla w|^2$ ve $\operatorname{div}(w_t \nabla w) = w_t \, \Delta w + \partial_t \, \tfrac12 |\nabla w|^2$ verir. $U$ üzerinden integral alırız. İntegrallenen fonksiyon ve türevi kompakt bir küme üzerinde sürekli olduğundan, $t$'ye göre türev integralin önüne geçer (@thm:mct-parameter-derivative). Diverjans teoremi şunları verir:
$$ \int_U |\nabla w|^2 \, dx = -\int_U w \, \Delta w \, dx + \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-by-u}
$$ \frac{d}{dt} \, \frac12 \int_U |\nabla w|^2 \, dx = -\int_U w_t \, \Delta w \, dx + \int_{\partial U} w_t \, \partial_\nu w \, dS . $$ {#eq:pne-by-ut}
Birinci satır her an için bir özdeşliktir ve yalnızca $x$'in bir fonksiyonu için de geçerlidir. Şimdi denklemleri yerine koyarız. Laplace denkleminin, $w_t = \Delta w$ ısı denkleminin ve $w_{tt} = \Delta w$ dalga denkleminin bir çözümü için sırayla şunları elde ederiz:
$$ \int_U |\nabla w|^2 \, dx = \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-laplace-energy}
$$ \frac{d}{dt} \, \frac12 \int_U w^2 \, dx = -\int_U |\nabla w|^2 \, dx + \int_{\partial U} w \, \partial_\nu w \, dS , $$ {#eq:pne-heat-energy}
$$ \frac{d}{dt} \, \frac12 \int_U \big( w_t^2 + |\nabla w|^2 \big) \, dx = \int_{\partial U} w_t \, \partial_\nu w \, dS . $$ {#eq:pne-wave-energy}
Isı denklemi için sol taraf $\int_U w \, w_t \, dx = \int_U w \, \Delta w \, dx$'tir. Dalga denklemi için $\int_U w_t w_{tt} \, dx$ artı @eq:pne-by-ut eşitliğinin sol tarafıdır ve $w_t \, \Delta w$'nin integralleri birbirini götürür.

$\partial U$ üzerindeki integraller, bütün $t$'ler için $\partial U$ üzerinde $w = 0$ ise $0$'dır, orada $\partial_\nu w = 0$ ise de öyledir. Geriye kalanın bir işareti vardır.

::: definition def:pne-energy-method (Enerji yöntemi) {lean="none: an informal description of a method, not a definition to state"}
Bir diferansiyel denklem için **enerji yöntemi** (energy method), denklemi bilinmeyen fonksiyonla, onun $t$'ye göre türeviyle ya da onu içeren başka bir ifadeyle çarpar. Sonra kısmi integrasyon yapar ve sonuçlarını, geriye kalan integrallerin işaretinden çıkarır.
:::

Teklik için, verileri aynı olan iki çözümün $w$ farkını alın. Denklemler doğrusaldır, dolayısıyla $w$ denklemi $0$ verileriyle çözer. $\partial U$ üzerinde $w = 0$ ise Laplace denklemi için $\int |\nabla w|^2$, $0$'dır. Isı için $\frac12 \int w^2$ büyümez, dalgalar için $\frac12 \int (w_t^2 + |\nabla w|^2)$ sabittir. Üç durumda da $w = 0$ çıkar.

Enerji, maksimum ilkesinden daha az şey görür: değerleri değil, $w$'nin bir integralini sınırlar. Ama hiçbir karşılaştırma fonksiyonu gerektirmez, normal türevleri değerler kadar kolay ele alır ve maksimum ilkesi olmayan dalgalar için de işler.

::: example ex:pne-first (Bir biçim, iki enerji)
$U = (0, 1)$ olsun. $e^{-\pi^2 t} \sin \pi x$ fonksiyonu ısı denklemini çözer ve $\frac12 \int_0^1 u^2 \, dx = \frac14 e^{-2\pi^2 t}$'dir. Bu sayının türevi $-\frac{\pi^2}{2} e^{-2\pi^2 t}$'dir ve bu, @eq:pne-heat-energy eşitliğinin söylediği gibi, $-\int_0^1 u_x^2 \, dx$'tir. $\cos \pi t \, \sin \pi x$ fonksiyonu dalga denklemini çözer. Enerjisi her anda $\frac{\pi^2}{4} ( \sin^2 \pi t + \cos^2 \pi t ) = \frac{\pi^2}{4}$'tür.
:::

::: pitfall pit:pne-boundary (Sınır enerjiyi besleyebilir)
$u = x^2 + 2t$ fonksiyonu $(0, 1)$ üzerinde ısı denklemini çözer ve $\int_0^1 u^2 \, dx$ büyür. $x = 1$'deki sınır integrali $u \, u_x = 2(1 + 2t)$'dir ve bu ısı uçtan girer. Bir enerjinin düştüğünü söylemeden önce sınır terimlerine bakın.
:::

::: check chk:pne-opening
1. $w = 0$ ve $\partial_\nu w = 0$ dışında hangi sınır koşulları @eq:pne-heat-energy içindeki sınır integralini en çok $0$ yapar?
2. $U$ üzerinde $w_t = \Delta w - w$ ve $\partial U$ üzerinde $w = 0$ olsun. $\frac12 \int_U w^2 \, dx$'in türevi nedir?
3. Birim disk üzerinde $w = xy$ için @eq:pne-laplace-energy eşitliğinin iki tarafını hesaplayın.
:::
