---
title: Siklotomik genişlemeler
source: content/A5-galois-theory/07-cyclotomic/index.md
source_hash: "037a6bda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\zeta_n = e^{2\pi i/n}$ ile üretilen $\mathbb{Q}(\zeta_n)$ cismi, sonlu cisimlerden sonra temel teoremin elle uygulanabildiği ikinci ailedir. Galois grubu, $n$ modülünde tersinir elemanlar grubudur. Bu yüzden her alt grubu listeleyebiliriz ve her alt cismi, birim köklerin bir yan küme üzerinden alınan toplamı olarak bulabiliriz.

$n = 7$ için grup, mertebesi 6 olan devirli bir gruptur ve mertebesi 2 olan tek bir, mertebesi 3 olan tek bir alt grubu vardır. $\{1, -1\}$ alt grubu her kökü karmaşık eşleniğiyle eşler ve bu çiftlerin toplamları $2\cos(2\pi k/7)$ sayılarıdır. $\{1, 2, 4\}$ alt grubu altı kökü iki üçlüye ayırır ve üçlülerin toplamları $(-1 \pm \sqrt{-7})/2$ sayılarıdır (@fig:cycl-opening).

::: figure fig:cycl-opening {fig=a5-cycl-opening width=0.95}
$\zeta = e^{2\pi i/7}$ olmak üzere altı ilkel yedinci birim kök $\zeta^k$, iki biçimde gruplanmış. Solda: $\{\zeta, \zeta^2, \zeta^4\}$ ve $\{\zeta^3, \zeta^5, \zeta^6\}$ üçlüleri; toplamları $(-1 \pm \sqrt{-7})/2$, $\mathbb{Q}(\sqrt{-7})$ cismini üretir. Sağda: $\{\zeta^k, \zeta^{-k}\}$ çiftleri; toplamları $2\cos(2\pi k/7)$, üçüncü dereceden $\mathbb{Q}(\cos(2\pi/7))$ cismini üretir.
:::

Bu bölüm önce $\zeta_n$'nin minimal polinomu olan $\Phi_n$ siklotomik polinomunu kurar ve her $n$ için $\mathbb{Q}$ üzerinde indirgenemez olduğunu ispatlar. İspat, aynı anda birçok asal modülünde indirgeme yapar ve Frobenius dönüşümünü kullanır. Sonra Galois grubunun $(\mathbb{Z}/n\mathbb{Z})^\times$ olduğunu görürüz ve yan kümeler üzerindeki toplamlar, yani Gauss periyotları, alt cisimleri üretir.

Bunu üç eski sonuç izler. $p = 17$ için Gauss periyotları, dört ikinci dereceden adımdan oluşan bir kule verir; böylece düzgün 17 kenarlı çokgenin çizimi elde edilir. Düzgün $n$-gen, ancak ve ancak $\varphi(n)$ 2'nin bir kuvveti ise çizilebilir. Ve her kuadratik cisim bir siklotomik cismin içinde yer alır. Burada ifade edilen Kronecker-Weber teoremi, Galois grubu değişmeli olan her cisim için aynı şeyi söyler. Son iki kısım $\Phi_n$'yi bir asal modülünde indirger ve bölümü karesel karşılıklılığa bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cisimdeki birim kökleri saymak ve ilkel olanları ayırt etmek;
- $\Phi_n$'yi $x^n - 1 = \prod_{d \mid n} \Phi_d$ eşitliğinden hesaplamak ve katsayılarının neden tam sayı olduğunu açıklamak;
- $\Phi_n$'nin $\mathbb{Q}$ üzerinde indirgenemez olduğunu ispatlamak ve böylece $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$ olduğunu göstermek;
- $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$ grubunu $(\mathbb{Z}/n\mathbb{Z})^\times$ ile özdeşleştirmek ve küçük $n$ için alt grup ve alt cisim kafeslerini çizmek;
- Gauss periyotlarından $\mathbb{Q}(\zeta_p)$'nin bir alt cismini bulmak ve $\cos(2\pi/17)$ değerini karekökler yoluyla çözmek;
- hangi düzgün çokgenlerin çizilebilir olduğuna karar vermek;
- $\mathbb{Q}(\zeta_p)$'nin kuadratik alt cismini bulmak ve bir kuadratik cismi bir siklotomik cismin içine yerleştirmek;
- $\Phi_n$'nin bir $q$ asalı modülünde nasıl çarpanlarına ayrıldığını önceden söylemek ve $q \equiv 1 \pmod n$ olan sonsuz çoklukta asal bulunduğunu ispatlamak.

## Ön koşullar

Bölüm 6'dan [[galois-group|Galois grubunu]], [[galois-extension|Galois genişlemelerini]] (@thm:ftgt-galois-equiv) ve temel teoremi (@thm:ftgt-fundamental) bilmeniz gerekir. Bölüm 5'ten [[frobenius-automorphism|Frobenius otomorfizmasını]] ve sonlu bir cismin bir elemanının eşleniklerini (@prop:ffld-conjugates) bilmeniz gerekir. Bölüm 3'ten [[constructible-number|çizilebilir sayıları]] ve [[fermat-prime|Fermat asallarını]] (@thm:rcc-polygon-necessary) bilmeniz gerekir. A4'ten [[gauss-lemma|Gauss lemmasını]] (@prop:pring-irreducible-over-fraction-field), [[frobenius-map|Frobenius dönüşümünü]] ve bir polinomun bir asal modülünde indirgenmesini (@thm:irrt-mod-p) bilmeniz gerekir. Bölüm 4'ten katlı kökler için türev testini (@thm:sepn-multiple-root) bilmeniz gerekir. A3'ten Euler fonksiyonu $\varphi$'yi (@def:euler-phi), [[group-of-units|tersinir elemanlar grubu]] $U(n)$'yi (@def:grp-units-mod-n), [[cyclic-group|devirli grupları]] ve $F^\times$ grubunun her sonlu alt grubunun devirli olduğu bilgisini (@prop:fab-field-cyclic) bilmeniz gerekir.
