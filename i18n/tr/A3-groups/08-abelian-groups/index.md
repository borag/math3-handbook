---
title: Sonlu üreteçli değişmeli gruplar
source: content/A3-groups/08-abelian-groups/index.md
source_hash: "b06bb01c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemin tam sayı koordinatlı noktalarını işaretleyin ve @fig:fab-opening içindeki gibi her $(x, y)$ noktasına 5 modülünde $x + 2y$ sayısını etiket olarak yazın. Etiketi $0$ olan noktalar, $(3, 1)$ ve $(1, 2)$ ile gerilen daha küçük bir $L$ ızgarası oluşturur ve diğer her etiket $L$ boyunca tekrar eder. $(3, 1)$ ve $(1, 2)$ vektörlerinin gölgeli paralelkenarı, her etiketten tek bir nokta içerir. Etiketler $\mathbb{Z}/5$ grubunu, yani $\mathbb{Z}^2 / L$ bölüm grubunu oluşturur. Bu grubun mertebesi olan $5$, paralelkenarın alanına, yani $3 \cdot 2 - 1 \cdot 1$ determinantına eşittir.

::: figure fig:fab-opening {fig=a3-fab-opening width=0.8}
$\mathbb{Z}^2$ içindeki $(x, y)$ noktasının etiketi $x + 2y \bmod 5$ sayısıdır. Etiketi $0$ olan büyük noktalar, oklarla çizilen ve $(3, 1)$ ile $(1, 2)$ tarafından gerilen $L$ alt kafesini oluşturur. Gölgeli paralelkenar her etiketten bir nokta içerir ve alanı $\det = 5$'tir.
:::

Her sonlu üreteçli değişmeli grup bu biçimde ortaya çıkar: bir $\mathbb{Z}^n$ ızgarasının, daha küçük bir bağıntı ızgarasına göre bölümü olarak. Bu bölüm bütün bu grupları bulur. Öklid algoritmasının matris biçimi olan tam sayılı satır ve sütun işlemleri, bağıntıları köşegen bir biçime, yani Smith biçimine getirir. Gruba bu biçimden bakarak, her $d_i$ bir sonrakini böleceği biçimde, $\mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ devirli grupların çarpımı olarak okuruz. Çin kalan teoremi çarpanları, mertebesi asal kuvvet olan devirli gruplara daha da ayırır. Elemanları sayarak iki listenin de grup tarafından belirlendiğini gösteririz. Bir uygulama olarak $n$ modülündeki tersinir elemanların $U(n)$ gruplarının yapısını buluruz ve hangi $n$ değerleri için devirli olduklarına karar veririz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir değişmeli grubu toplamsal yazmak ve sonlu üreteçli bir grubu üreteçler ve bağıntılarla anlatmak;
- bir değişmeli grubun burulma alt grubunu bulmak;
- bir vektör listesinin $\mathbb{Z}^n$ için taban olup olmadığına karar vermek ve rankın neden iyi tanımlı olduğunu açıklamak;
- tam sayılardan oluşan bir matrisin Smith biçimini dönüştürücü matrisleriyle birlikte hesaplamak ve minörlerle kontrol etmek;
- bir bağıntı matrisinden sonlu üreteçli bir değişmeli grubu okumak ve bir alt kafesin indeksini bulmak;
- değişmez çarpanlar ile elemanter bölenler arasında dönüşüm yapmak ve verilen mertebedeki değişmeli grupları sıralamak;
- $U(n)$ grubunun yapısını ve üssünü bulmak ve devirli olup olmadığına karar vermek.

## Ön koşullar

F1'den kalanlı bölmeyi (@thm:division-algorithm), [[greatest-common-divisor|en büyük ortak böleni]] ve Bézout özdeşliğini (@thm:bezout), tek türlü çarpanlara ayırmayı (@thm:fundamental-theorem-arithmetic) ve Euler fonksiyonunu (@def:euler-phi) bilmeniz gerekir. A1'den [[elementary-matrix|elemanter matrisleri]] (@def:elementary-matrix), [[determinant|determinantları]] (@def:determinant) ve ek matrisi (@prop:adjugate) bilmeniz gerekir. 1 ile 7 arasındaki bölümlerden [[cyclic-group|devirli grupları]], [[quotient-group|bölüm gruplarını]], birinci izomorfizma teoremini ve $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ biçimindeki Çin kalan teoremini (@thm:sdp-crt) bilmeniz gerekir.
