---
title: Notlar
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/notes.md
source_hash: "ea38462a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid algoritması polinomlardan daha eskidir. Simon Stevin onu on altıncı yüzyılda polinomlara uyguladı ve @sec:minp-polynomials içindeki ispatlar, F1 Bölüm 9'daki tam sayı ispatlarını örnek alır.

Arthur Cayley, matrisler üzerine 1858 tarihli makalesinde Cayley-Hamilton teoremini ifade etti [@cayley1858]. Teoremi $2 \times 2$ matrisler için kontrol etti, $3 \times 3$ matrisler için de kontrol ettiğini söyledi ve genel bir ispatı gerekli görmedi. William Rowan Hamilton, birkaç yıl önce teoremin bir durumunu kuaterniyonların doğrusal fonksiyonları için bulmuştu [@hamilton1853]. Ferdinand Georg Frobenius ilk genel ispatı 1878'de verdi [@frobenius1878]. Aynı makalede bir matrisi sıfırlayan en küçük dereceli polinomu tanımladı. Bu polinomun, matrisi sıfırlayan her polinomu böldüğünü ve karakteristik polinomla aynı indirgenemez çarpanlara sahip olduğunu gösterdi. Thomas Hawkins bu hikâyeyi ve onun Weierstrass ile Kronecker'in kanonik biçimler üzerindeki çalışmasıyla nasıl birleştiğini anlatır [@hawkins1977].

Camille Jordan, 1870'te yerine koyma grupları üzerine çalışmasında bir köşegen kısma ve bir nilpotent kısma ayırmayı kullandı. Claude Chevalley bunu 1951'de cebirsel gruplar için bir araç hâline getirdi [@chevalley1951] ve ayrışım bugün iki adı birden taşır. $\mathbb{F}_p(t)$ gibi bir cisim üzerinde bir polinom indirgenemez olabilir ve yine de daha büyük bir cisimde katlı bir köke sahip olabilir. Orada bir operatörün yarı basit kısmı var olmayabilir ve teori mükemmel cisimlere ihtiyaç duyar.

N. J. Fine ve I. N. Herstein, 1958'de sonlu bir cisim üzerindeki nilpotent matrisleri saydılar [@fine1958]. Sonuçları olan $q^{n^2 - n}$ basittir ve bilinen her ispatı ifadesinden daha uzundur.

## Buradan nereye

Bölüm 6, bir birincil bileşen olan $\ker (T - \lambda I)^e$ uzayını alır, onun üzerinde $T - \lambda I$ nilpotent operatörünü inceler ve zincirlerden oluşan bir taban bulur: Jordan biçimi. Bölüm 7, $V$ uzayını $F[x]$ üzerinde bir modül olarak okur ve burada $x$, $T$ gibi etki eder. O zaman @sec:minp-polynomials içindeki aritmetik, bütün uzayın teorisi olur ve rasyonel kanonik biçim her cisim üzerinde ortaya çıkar. D1 Bölüm 6'da bir doğrusal indirgeme bağıntısının bir karakteristik polinomu vardır: bu polinom, çözümlerinin uzayı üzerindeki kaydırmanın minimal polinomudur. Krylov dizisi sayısal doğrusal cebirde, Bölüm 14'te geri döner. Orada Lanczos ve Arnoldi yöntemleri $v, Av, A^2 v, \dots$ ile çalışır ve $A^k$ matrisini hiç oluşturmaz.

## Başka kitaplar

[@axler2024, Bölüm 5], özdeğerler teorisini determinant kullanmadan minimal polinomdan kurar ve Cayley-Hamilton teoremini sonradan ispatlar. [@hoffmankunze1971, Bölüm 4 ve 6], $F[x]$ aritmetiğini ve birincil ayrışımı, $T$'nin polinomları olan $E_i$ izdüşümleriyle ispatlar; ayrıca köşegenleştirilebilir bir kısma ve bir nilpotent kısma ayrışımı da ispatlar. [@roman2008, Bölüm 8] aynı sonuçları modüller diliyle verir. [@hornjohnson2013, Kısım 3.3], karmaşık bir matrisin minimal polinomunu ve bunun Bölüm 6'daki Jordan biçimiyle bağlantısını ele alır. [@lang2002, Bölüm XIV], Cayley-Hamilton teoremini değişmeli bir halka üzerinde ispatlar.
