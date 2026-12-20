---
title: A2'nin kanonik biçimlerinin yeniden elde edilmesi
source: content/A4-rings/10-canonical-forms/index.md
source_hash: "a48d71d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, Bölüm 6 ve 7, bir cisim üzerindeki kare matrisleri benzerliğe göre sınıflandırdı. Jordan biçimini genelleştirilmiş özuzaylardan ve zincirlerden, rasyonel kanonik biçimi ise devirli alt uzaylardan ve $xI - A$ matrisinin Smith biçiminden kurdu. Her ispat kendi amacı için yapılmıştı. Bu kitabın Bölüm 9'u, bir esas ideal bölgesi üzerindeki her sonlu üreteçli modül için tek bir teorem ispatladı. Bu bölüm o teoremi $F[x]$ halkasına ve bir matrisin $V_A$ modülüne uygular ve A2'nin iki biçimini de sonuç olarak elde eder.

@fig:canf-opening içindeki resim, tek bir matris için bütün yolu gösteriyor. $A$ matrisi, $V_A$ modülünü $xI - A$ aracılığıyla sunar. $xI - A$ matrisinin Smith normal biçimi değişmez çarpanları verir ve bunlar rasyonel kanonik biçimi verir. Değişmez çarpanların asal kuvvet çarpanları, yani elemanter bölenler, özdeğerler $F$ içinde olduğunda Jordan biçimini verir.

::: figure fig:canf-opening {fig=a4-canf-opening width=1.0}
Tek bir matris ve onun üç biçimi. Solda: tam sayılardan oluşan $3 \times 3$ boyutunda bir $A$ matrisi. İkincisi: $\mathbb{Q}[x]$ üzerinde $xI - A$ matrisinin Smith normal biçimi; tek değişmez çarpanı $(x - 1)^2(x - 2)$'dir. Üçüncüsü: rasyonel kanonik biçim, yani bu çarpanın eşlik matrisi. Sağda: Jordan biçimi; $J_2(1)$ ve $J_1(2)$ blokları boyalı.
:::

Bölüm önce $V_T$ modülünü $F[x]$ üzerinde sonlu üreteçli bir burulma modülü olarak okur ve $xI - A$ matrisinin onu sunduğunu ispatlar. Sonra yapı teoremi rasyonel kanonik biçimi, benzerlik testini ve Jordan biçimini verir. $A - \lambda I$ matrisinin kuvvetlerinin rankları, tekliğe ilişkin teoremin sayma argümanıyla Jordan bloklarını sayar. Cayley-Hamilton teoremi ve köşegenleştirilebilir bir matris için test, değişmez çarpanlardan çıkar. Bir sözlük, A3'teki değişmeli grupları A2'deki operatörlerle eşleştirir. Bölüm, sonlu bir cisim üzerindeki $2 \times 2$ matrislerin benzerlik sınıflarıyla biter. Bir Go paketi, Bölüm 9'daki Smith normal biçimiyle bir rasyonel matrisin rasyonel biçimini ve Jordan biçimini hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektör uzayı üzerindeki $T$ operatörünü, $F[x]$ üzerinde sonlu üreteçli bir burulma modülü olan $V_T$ olarak, değişmez alt uzaylarını da alt modüller olarak okumak;
- $xI - A$ matrisinin her cisim üzerinde $V_A$ modülünün bir sunum matrisi olduğunu ispatlamak;
- bir matrisin rasyonel kanonik biçimini $xI - A$ matrisinin Smith normal biçiminden elde etmek ve varlığını ve tekliğini yapı teoreminden ispatlamak;
- iki matrisin benzer olup olmadığına karar vermek ve benzerliğin cisme bağlı olmadığını göstermek;
- Jordan biçimini elemanter bölenlerden elde etmek ve Jordan bloklarını $A - \lambda I$ matrisinin kuvvetlerinin ranklarından saymak;
- Cayley-Hamilton teoremini yeniden ispatlamak, minimal polinomu değişmez çarpanlardan bulmak ve bir matrisin köşegenleştirilebilir olup olmadığına karar vermek;
- sonlu değişmeli gruplar hakkındaki bir önermeyi operatörler hakkında bir önermeye çevirmek ve tersini yapmak;
- sonlu bir cisim üzerindeki $2 \times 2$ matrislerin benzerlik sınıflarını ve o cisim üzerinde $\mathrm{GL}_2$ grubunun eşlenik sınıflarını saymak.

## Ön koşullar

Bölüm 4'ten, $F[x]$ halkasının bir [[euclidean-domain|Öklid bölgesi]], dolayısıyla bir [[principal-ideal-domain|esas ideal bölgesi]] olduğunu ve indirgenemez bir polinomun bir [[maximal-ideal|maksimal ideal]] ürettiğini bilmeniz gerekir. Bölüm 8'den [[module|modülleri]], [[submodule|alt modülleri]], [[cyclic-module|devirli modülleri]], [[module-direct-sum|direkt toplamları]], [[module-presentation|sunum matrislerini]] ve sıfırlayanları bilmeniz gerekir. Bölüm 9'dan [[smith-normal-form|Smith normal biçimini]], [[structure-theorem-pid|yapı teoremini]], bir modülün [[module-invariant-factors|değişmez çarpanlarını]] ve [[module-elementary-divisors|elemanter bölenlerini]] ve @thm:snf-uniqueness teoreminin ispatını bilmeniz gerekir. A2'den [[module-of-operator|operatörün modülünü]], [[cyclic-subspace|devirli alt uzayları]], [[companion-matrix|eşlik matrislerini]], [[minimal-polynomial|minimal polinomu]], [[jordan-block|Jordan bloklarını]], [[jordan-form|Jordan biçimini]] ve [[rational-canonical-form|rasyonel kanonik biçimi]] bilmeniz gerekir. A3'ten [[conjugacy-class|eşlenik sınıflarını]], [[centralizer|merkezleyenleri]] ve [[general-linear-group|genel doğrusal grubu]] bilmeniz gerekir.
