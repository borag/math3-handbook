---
title: "Vektör demetleri üzerinde koneksiyonlar ve Levi-Civita koneksiyonu"
source: content/G8-riemannian-geometry/02-levi-civita-connection/index.md
source_hash: "8da9dbff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim küre üzerinde bir enlem çemberinin çevresinde bir kez yürüyün ve yanınızda bir ok taşıyın. Oku küreye teğet tutuyor ve onu yüzeyin sizi zorladığından fazla döndürmüyorsunuz. Geri geldiğinizde ok başka bir yönü gösterir. Kuzey kutbundan $60^\circ$ uzaktaki çember üzerinde tam karşıt yönü gösterir. @fig:lcc-opening içindeki resim bunun ardındaki hesabı gösterir: bir teğet alanın $\mathbb{R}^3$ içinde türevi alınır ve türevin yalnızca teğet bileşeni tutulur.

::: figure fig:lcc-opening {fig=g8-lcc-opening width=1.0}
Birim küre üzerinde bir teğet alan ve türevi. (a) Kuzey kutbundan $60^\circ$ uzaktaki çember boyunca doğuyu gösteren $X$ birim alanı. (b) Çember boyunca, $\mathbb{R}^3$ içinde alınan $X'$ türevi. Uzunluğu $1$'dir ve ekseni gösterir, dolayısıyla küreye teğet değildir. (c) $X'$'nün teğet bileşeni. Uzunluğu $\cos 60^\circ = 0.5$'tir ve kuzeyi gösterir. Bütün oklar uzunluklarının yarısıyla çizilmiştir.
:::

$\mathbb{R}^N$ içinde bulunmayan bir manifoldun, içinde türev alıp sonra izdüşüm yapılacak bir dış uzayı yoktur. Bu bölüm, bir Riemann metriğine ait olan türevi bulur.

İki kural, herhangi bir vektör demeti üzerinde bir koneksiyonu tanımlar ve $1$-formlardan oluşan bir matris onu betimler (Kısım 2.1 ve 2.2). Koneksiyon vektörleri eğriler boyunca taşır (Kısım 2.3) ve başka demetlere geçer (Kısım 2.4). Eğriliği, ancak ve ancak her noktanın yakınında paralel çatılar varsa sıfırdır (Kısım 2.5). O zaman onu temel gruptan bir homomorfizma betimler (Kısım 2.6).

Bir Riemann manifoldunun teğet demeti üzerinde tek bir koneksiyon metriği korur ve burulmasızdır (Kısım 2.7). Ortonormal çatılar onu hesaplar ve o, Hesse formunu ve diverjansı verir (Kısım 2.8). Bir program taşımayı hesaplar (Kısım 2.9).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kesitler üzerindeki bir operatörün koneksiyon olup olmadığına karar vermek ve bir çatıdaki $1$-form matrisini hesaplamak;
- doğrusal bir diferansiyel denklem çözerek bir vektörü bir eğri boyunca taşımak;
- eğriliği yapı denklemiyle hesaplamak ve paralel çatıların var olup olmadığını test etmek;
- düz demetleri temel grubun homomorfizmalarıyla betimlemek;
- Levi-Civita teoremini ispatlamak ve Christoffel sembollerini bir metrikten hesaplamak;
- bir ortonormal çatının koneksiyon formlarını bulmak;
- Hesse formunu, diverjansı ve Killing denklemini $\nabla$ ile yazmak;
- paralel taşımayı dual sayılarla ve Runge-Kutta adımlarıyla hesaplamak.

## Ön koşullar

Bu kitabın Bölüm 1'i: ortonormal çatılar, çarpımlar, bölüm uzayları, iki yanlı değişmez metrikler ve bir metriğin yoğunluğu. G4'ten: çatılarıyla birlikte bir [[vector-bundle|vektör demeti]], [[exterior-derivative|dış türev]], [[lie-bracket-vector-fields|Lie parantezi]] ve Frobenius teoremi. G5'ten: [[covering-space|örtü uzayları]] ve [[fundamental-group|temel grup]]. N3'ten: Picard ve Lindelöf teoremi. G3'ten, yüzeylerin durumu olarak: Christoffel sembolleri ve izdüşümle kovaryant türev.
