---
title: "Yüklemsellik ve Γ₀ ordinali"
source: content/F13-proof-theory/11-predicativity/index.md
source_hash: "33598ff3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki çocuk bir oyun oynar. Sırayla bir sayı söylerler ve bu sayının bir öncekinden büyük olması gerekir. “Bir fazlası” sıkıcı olunca biri yeni bir sözcük bulur: bir milyon, bir milyon kere milyon. Oyun bitmez, ama sözcükler tekrar tekrar tükenir.

Bu oyunu ordinallerle oynayın. Toplamlar ve $\omega$'nın kuvvetleri $\varepsilon_0$'ın altındaki her ordinale götürür, ama $\varepsilon_0$'ın kendisine götürmez, çünkü $\omega^{\varepsilon_0} = \varepsilon_0$'dır. Demek ki @fig:pdic-opening içindeki her dik okta yeni bir sözcüğe, daha sonra bir başkasına ihtiyacınız vardır.

::: figure fig:pdic-opening {fig=f13-pdic-opening width=0.95}
İki doğru da aynı ordinalleri gösterir; resim ölçekli değildir. Bir ok, aşağıdaki $\alpha$'dan yukarıdaki $\omega^{\alpha}$'ya gider. Okların çoğu sağa yatıktır. Dik olanlar $\omega^{\alpha} = \alpha$ olan ordinallerde durur. Bunlar $\varepsilon_0, \varepsilon_1, \varepsilon_2$ ve devamıdır; onları yeni bir fonksiyonun listelemesi gerekir.
:::

Şimdi sözcükleri fonksiyonlar üretsin ve siz fonksiyonları, adı zaten olan ordinallerle numaralayın. Hiçbir adın ulaşmadığı ordinallerin bir ilki var mıdır? Vardır. Adı $\Gamma_0$'dır ve bu bölüm onun üzerinedir.

Oyunun kuralı, yani yalnızca zaten adı olanı kullanmak, tanımlar için de bir kuraldır. Bazı matematikçiler, bir kümenin yalnızca kendisinden önce var olan kümelerle tanımlanmasını istediler. Böyle tanımlara yüklemsel denir. 1960'larda S. Feferman ve K. Schütte birbirlerinden bağımsız olarak, $\Gamma_0$'ın, bu tür sistemlerin gerekçelendirebildiği iyi sıralamaların limiti olduğunu buldular. Aynı ordinal, kâğıda çizebileceğiniz sonlu ağaçlar hakkındaki bir teoremin içinde de gizlidir.

@sec:pdic-opening, $\varepsilon_0$'ın birkaç adım ötesine gider. @sec:pdic-veblen fonksiyonları ve $\Gamma_0$'ı kurar, @sec:pdic-codes ise $\Gamma_0$'ın altındaki bütün ordinalleri sonlu kodlara dönüştürür. @sec:pdic-girard-hirst, bir adım yukarı çıkmanın bedelini sorar. @sec:pdic-ramified kümeleri düzeylere koyar, @sec:pdic-elimination kesmeleri bunların türetimlerinden kaldırır, @sec:pdic-gamma ise bu yolun $\Gamma_0$'ın altında kaldığını gösterir. @sec:pdic-kruskal, Kruskal teoremini ispatlar ve onun içinde $\Gamma_0$'ı bulur. Programlar @sec:pdic-computing kısmındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\varphi_{\alpha}$ fonksiyonlarıyla hesap yapmak ve onların iki değerini karşılaştırmak;
- $\Gamma_0$'ın altındaki bir ordinali normal biçiminde ve sonlu bir kod olarak yazmak;
- bir $X$ sıralamasından $\omega^X$ sıralamasına geçen adımın bedelinin neden bir Turing sıçraması olduğunu açıklamak;
- düzeylere konmuş kümeler içeren bir formülün rankını ve kesmeleri kaldırıldıktan sonra bir türetimin yüksekliğini bulmak;
- $\Gamma_0$ limitinin yüklemsel matematik için ne anlama geldiğini, onun hakkında neyin ispatlandığını ve neyin tartışmalı olduğunu söylemek;
- sonsuz sayıda sonlu ağaç arasında, sonraki bir ağaca gömülebilen bir ağaç olduğunu ispatlamak.

## Ön koşullar

F3'ten normal fonksiyonlara ve onların sabit noktalarına (@thm:tfr-fixed-point), ayrıca Cantor normal biçimiyle birlikte ordinal aritmetiğine (@thm:oar-cantor-normal-form) ihtiyacınız vardır. Bu ciltten Bölüm 3'ün kodlarına, sonsuz dallı türetimlere ve kesme elemesine (@sec:gent-omega-rule, @sec:gent-elimination), @sec:pdic-girard-hirst için de Bölüm 10'un $\mathsf{RCA}_0$ ve $\mathsf{ACA}_0$ teorilerine ihtiyacınız vardır. @sec:pdic-kruskal, @sec:pdic-codes kısmının hemen ardından okunabilir.
