---
title: "Bölenler ve doğru demetleri"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/index.md
source_hash: "a9abb7aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir polinom, sıfırları ve onların katlılıklarıyla, sabit bir çarpan farkıyla belirlenir. Kutuplar da listelenirse aynısı kompakt bir Riemann yüzeyi üzerindeki meromorf bir fonksiyon için geçerlidir. Noktaların tam sayı katsayılı bu listesi fonksiyonun bölenidir. @fig:divl-opening onu, cinsi $2$ olan bir yüzey üzerindeki $x$ ve $y$ fonksiyonları için gösterir. Kutupları kadar sıfırı olan her listenin bir fonksiyona ait olması gerekmez. Bu bölüm hangi listelerin bir fonksiyona ait olduğunu, en çok verilen kutupları olan kaç fonksiyon bulunduğunu ve bu fonksiyonların yüzeyi projektif uzaya nasıl gönderdiğini inceler.

::: figure fig:divl-opening {fig=g6-divl-opening width=1}
$y^2 = x^5 - 1$ yüzeyi. Kesikli eksen çevresindeki yarım dönüş $(x, y) \mapsto (x, -y)$ dönüşümüdür. Bu dönüşüm altı noktayı sabit bırakır: $\infty$ noktasını ve $y = 0$ olan beş $Q_0, \dots, Q_4$ noktasını. (a) $x$ fonksiyonunun öndeki $P_+$'da ve arkadaki $P_-$'de (içi boş nokta) basit sıfırları, $\infty$'da çift katlı bir kutbu vardır. (b) $y$ fonksiyonunun beş $Q_k$ noktasında basit sıfırları ve $\infty$'da $5$ mertebeli bir kutbu vardır. $\infty$'daki sayı oradaki mertebedir.
:::

Kısım 5.1 örnekleri toplar. Kısım 5.2 bölenleri, derecelerini ve sınıflarını tanımlar, küre ve bir simit üzerindeki sınıfları bulur. Kısım 5.3, kutupları $D$ ile sınırlanan fonksiyonların $L(D)$ vektör uzayını inceler. Kısım 5.4 ve 5.5 ikinci bir bakış verir: bir bölen, bir doğru demetinin bir kesitinin bölenidir ve demetin derecesi eğriliğin bir integralidir. Kısım 5.6, $L(D)$'nin bir tabanını homojen koordinatlar olarak kullanır ve yüzeyi projektif uzayda çizer. Kısım 5.7 demetlere (sheaf) bir bağlantıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{P}^1$, bir simit ve $y^2 = h(x)$ üzerinde bir fonksiyonun ya da bir diferansiyelin bölenini elle ve Go paketi `divisors` ile hesaplamak;
- $\mathbb{P}^1$ ya da $\mathbb{C}/\Lambda$ üzerindeki iki bölenin ne zaman doğrusal denk olduğuna karar vermek;
- bu örneklerde $L(D)$'nin bir tabanını bulmak ve her kompakt yüzey üzerinde $\dim L(D)$'yi $D$'nin derecesiyle sınırlamak;
- $O(D)$ doğru demetinin geçiş fonksiyonlarını yazmak ve onun kesitleri ile $L(D)$'deki fonksiyonlar arasında geçiş yapmak;
- bir doğru demetinin derecesini bir Hermitsel metrikten hesaplamak;
- bir doğrusal sistemin taban noktalarını ve projektif uzaya giden dönüşümünü bulmak ve $(\wp : \wp' : 1)$'in bir simidi bir kübik eğri olarak gömdüğünü ispatlamak.

## Ön koşullar

Bölüm 1'den meromorf fonksiyonların mertebelerine (@eq:rsurf-order), özdeşlik teoremine (@prop:rsurf-identity), @thm:rsurf-compact-constant teoremine, $\mathbb{P}^1$ üzerindeki rasyonel fonksiyonlara (@prop:rsurf-sphere-functions), projektif düzlem eğrilerine (@thm:rsurf-projective-curve) ve @eq:rsurf-second-chart ile birlikte $y^2 = x^5 - 1$ yüzeyine ihtiyacınız var. Bölüm 2'den holomorf bir dönüşümün derecesine (@thm:brc-degree, @cor:brc-simple-pole) ihtiyacınız var. Bölüm 3'ten diferansiyellere ve mertebelerine (@def:sdf-meromorphic-differential, @def:sdf-order, @prop:sdf-quotient), derecelerine (@thm:sdf-degree), $\partial$ ve $\bar{\partial}$ operatörlerine (@def:sdf-dolbeault) ve rezidülere (@def:sdf-residue) ihtiyacınız var. Bölüm 4'ten tek bir teoreme ihtiyacınız var: kompakt bir Riemann yüzeyinin sabit olmayan bir meromorf fonksiyonu vardır (@thm:hodg-functions-exist). N5'ten $\wp$ fonksiyonuna, onun diferansiyel denklemine (@thm:ell-differential-equation) ve eliptik bir fonksiyonun sıfırları ve kutupları hakkındaki teoremlere (@thm:ell-zeros-poles, @thm:ell-abel) ihtiyacınız var. G4'ten vektör demetlerine ve geçiş fonksiyonlarına (@def:vbd-vector-bundle, @def:vbd-transition, @thm:vbd-cocycle) ve Stokes teoremine (@thm:stk-stokes) ihtiyacınız var.
