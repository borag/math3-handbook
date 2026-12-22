---
title: "Bir kulüp ikiye bölünür"
source: content/C5-data-analysis/09-spectral-clustering/01-spc-opening.md
source_hash: "2248b1bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

W. Zachary 1970'ten 1972'ye kadar bir üniversitedeki karate kulübünü izledi. Hangi üye çiftlerinin dersler ve kulüp toplantıları dışında buluştuğunu kaydetti. Çalışma sırasında kulübün eğitmeni ile yöneticisi derslerin fiyatı konusunda anlaşmazlığa düştü. Kulüp ikiye bölündü ve Zachary her üyenin hangi kulübe katıldığını kaydetti [@zachary1977]. `karate-edges.csv` dosyası 34 üye arasındaki 78 bağı, `karate-members.csv` ise her üyenin kulübünü tutar.

## Bir çizge olarak veri

Üyeleri, makaledeki gibi, 1'den 34'e kadar numaralandırın. Üye 1 eğitmendir ve 16 bağı vardır, üye 34 yöneticidir ve 17 bağı vardır. Bölünmeden sonra eğitmenin kulübünde 17, yöneticinin kulübünde 17 üye vardı. Çizgenin her üye için bir köşesi, her bağ için bir ayrıtı vardır. Bağlantılıdır.

A1'in Laplasyeni $L = D - A$'dır; burada $A$ komşuluk matrisi, $D$ de derecelerin köşegen matrisidir (@def:graph-laplacian). Özdeğerleri $0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_{34}$'tür. $\lambda_2$ için bir birim özvektör bir Fiedler vektörüdür ve $\lambda_2$, D3'ün cebirsel bağlantılılığıdır (@def:gmx-algebraic-connectivity). Kulüp için $\lambda_2 = 0.4685$, $\lambda_3 = 0.9092$ ve $\lambda_{34} = 18.1367$'dir.

@fig:spc-fiedler, Fiedler vektörünün 34 elemanını artan sırayla gösterir. İşaretini, üye 1'in elemanı negatif olacak biçimde sabitleriz. Tablo üyeleri elemanlarının işaretine ve katıldıkları kulübe göre sayar.

::: figure fig:spc-fiedler {fig=c5-spc-fiedler width=0.95}
Karate kulübünün Fiedler vektörünün 34 elemanı, artan sırayla; eğitmenin kulübü için diskler, yöneticinin kulübü için kareler. On beş eleman negatif, 19 eleman pozitiftir. Halkalarla işaretlenen iki eleman, üye 3 ve 9'un elemanları, pozitiftir ama eğitmenin kulübüne aittir. En küçük eleman olan $-0.4228$ üye 17'nindir.
:::

| elemanın işareti | eğitmenin kulübü | yöneticinin kulübü |
| --- | --- | --- |
| negatif | 15 | 0 |
| pozitif | 2 | 17 |

İşaret iki üyeyi, 3 ve 9'u, yanlış yerleştirir ve ikisinin de elemanı 0'a yakındır. Üye 3'ün elemanı 0.0232'dir; eğitmenin kulübünün altı üyesiyle ve yöneticinin kulübünün dört üyesiyle bağı vardır, üye 9 da bunların arasındadır. Üye 9'un elemanı 0.0516'dır; eğitmenin kulübünün iki üyesiyle ve yöneticinin kulübünün üç üyesiyle bağı vardır. 0'a yakın bir üye, grupların arasındaki bir üyedir ve çizge onu güvenle yerleştiremez.

## Neden bir özvektörün işareti

Laplasyenin kuadratik formu $f^{\mathsf T} L f = \sum_{\{i, j\} \in E} (f_i - f_j)^2$'dir (@prop:laplacian-form). Sabit vektörler 0 verir; Fiedler vektörü ise onlara ortogonal birim vektörler arasında en küçük değeri verir (@eq:gmx-fiedler-min). Demek ki her ayrıtın iki ucuna yakın değerler verir ve ortalaması 0, uzunluğu 1 olduğundan yine de değişmek zorundadır. İki yoğun grubu ve aralarında az sayıda ayrıtı olan bir çizge buna en iyi yanıtı verir: her grupta bir değer ve aradaki az sayıda ayrıt boyunca bir sıçrama. O zaman işaret grupları okur.

@sec:spc-cuts kısmı bunu kesinleştirir. Dengesi verilen iki gruba en iyi ayrım zor bir kombinatoryal problemdir ve Fiedler vektörü onun bir gevşetmesini çözer. İşarete göre ayrım 10 bağı, üyelerin seçtiği ayrım ise 11 bağı keser.

## Noktalardan çizgelere

Verinin çoğu çizge olarak değil, noktalar olarak gelir. Bölüm 7 noktaları merkezlere olan uzaklıklarına göre kümeledi ve @fig:kmc-rings, k-ortalamaların ayıramadığı iki halkayı gösterdi. Bir halkanın her noktası aynı halkanın başka noktalarına yakındır ve halkalar birbirinden uzaktır. Her noktayı yakın komşularıyla birleştiren bir çizgenin iki bağlantılı bileşeni bu iki halkadır. Laplasyen bu bileşenleri sıfır uzayında görür (@thm:laplacian-components).

::: check chk:spc-opening
1. Kulübün çizgesinin 34 köşesi ve 78 ayrıtı vardır. Derecelerin toplamını ve $L$'nin izini bulun.
2. Bağlantılı bir çizgenin Fiedler vektörünün neden iki işaretten de elemanları vardır?
3. Kulübün Fiedler vektörünün işaretini değiştirin. O zaman işaret hangi üyeleri yanlış yerleştirir?
:::
