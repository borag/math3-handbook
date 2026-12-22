---
title: Neden “çözülebilir” sözcüğü
source: content/A3-groups/10-solvable-nilpotent/03-solv-galois.md
source_hash: "5bb32f45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkinci dereceden denklemin formülü, $x^2 + bx + c$ polinomunun köklerini $+$, $-$, $\times$, $\div$ işlemleriyle ve tek bir karekökle yazar. Üçüncü ve dördüncü dereceden denklemler için küpköklerle ve dördüncü dereceden köklerle yazılan aynı türden formüller vardır. Rasyonel katsayılı bir polinomun bir kökü, rasyonel sayılardan bu işlemlerle ve $k$. dereceden kökler alarak elde edilebiliyorsa köklü ifadelerle ifade edilebilir. Polinomun bütün kökleri köklü ifadelerle ifade edilebiliyorsa polinom köklerle çözülebilirdir. Bu bölümdeki grupların adı bu sorudan gelir. Bu kısım cevabı söyler ve formülü olmayan bir beşinci dereceden polinom gösterir. İspatları A5 cildi verir.

## Galois grupları

$f$, rasyonel katsayılı ve $\mathbb{C}$ içinde $\alpha_1, \dots, \alpha_n$ gibi farklı köklere sahip bir polinom olsun. $f$'nin Galois grubu, rasyonel katsayılı her polinom bağıntısını koruyan $\sigma$ kök permütasyonlarının grubudur: $h(\alpha_1, \dots, \alpha_n) = 0$ ise $h(\alpha_{\sigma(1)}, \dots, \alpha_{\sigma(n)}) = 0$ olur. Bu grup $S_n$'nin bir alt grubudur. $x^2 - 2$ için bu grup $S_2$'nin tamamıdır, çünkü $\sqrt 2 \leftrightarrow -\sqrt 2$ yer değiştirmesi her rasyonel bağıntıyı korur. $x^2 - 4$ için grup aşikârdır, çünkü $\alpha_1 - 2 = 0$ bağıntısı $\alpha_1 = 2$ kökü için doğrudur, $-2$ için doğru değildir.

Galois köklü ifadeleri gruplarla ilişkilendirdi. Bir $\sqrt[k]{a}$ kök alma işlemi, bölüm grubu değişmeli olan bir adıma karşılık gelir ve köklü ifadelerle yazılan bir formül bu tür adımların bir zinciridir. A5 cildi bunu kesinleştirir ve şu teoremi ispatlar.

*Galois teoremi.* Rasyonel katsayılı bir polinom, ancak ve ancak Galois grubu çözülebilir ise köklerle çözülebilirdir.

@thm:solv-sn gereğince $S_2$, $S_3$ ve $S_4$ grupları çözülebilirdir ve bunların bütün alt grupları da çözülebilirdir (@thm:solv-closure). Bu yüzden dördüncü ve daha düşük dereceli her denklem köklerle çözülebilir. Bu, klasik formüllerle uyum içindedir. Beşinci derecede Galois grubu $S_5$ olabilir ve bu grup çözülebilir değildir.

## Formülü olmayan bir beşinci dereceden polinom

$f(x) = x^5 - 4x + 2$ olsun. Akıl yürütmenin grup teorisi kısmını gösteririz ve cisim teorisinden kullandığı iki olguyu ifade ederiz.

*Polinom indirgenemezdir.* Eisenstein ölçütünü kullanırız. $h$ tam sayı katsayılı bir polinom olsun ve $p$, $h$'nin baş katsayı dışındaki her katsayısını bölen bir asal olsun. $p$ baş katsayıyı bölmüyorsa ve $p^2$ sabit terimi bölmüyorsa $h$, $\mathbb{Q}$ üzerinde daha düşük dereceli polinomların çarpımına ayrılmaz. $f$ için $p = 2$ alın: 2, $-4$'ü ve $2$'yi böler, $4$ ise $2$'yi bölmez.

*Tam üç gerçek kökü vardır.* $f'(x) = 5x^4 - 4$ türevi $x = \pm (4/5)^{1/4} \approx \pm 0.9457$ noktalarında sıfır olur. Bu noktalarda $f(-0.9457) \approx 5.03 > 0$ ve $f(0.9457) \approx -1.03 < 0$ olur. $x \to -\infty$ iken $f(x) \to -\infty$ ve $x \to \infty$ iken $f(x) \to \infty$ olduğundan grafik ekseni maksimumdan önce bir kez, iki kritik nokta arasında bir kez ve minimumdan sonra bir kez keser. @fig:solv-quintic-roots bunu gösterir. Diğer iki kök gerçek değildir ve birbirinin karmaşık eşleniğidir.

::: figure fig:solv-quintic-roots {fig=a3-solv-quintic-roots width=0.95}
$x^5 - 4x + 2$ polinomu. Solda: dikey ekseni sıkıştırılmış grafiği gerçek ekseni $-1.5185$, $0.5085$ ve $1.2436$ civarında üç kez keser. Sağda: karmaşık düzlemdeki beş kök. Gerçek olmayan iki kök $z \approx -0.1168 + 1.4384\,i$ ve eşleniği $\bar z$'dir ve karmaşık eşlenik alma bunların yerini değiştirir.
:::

*Galois grubu $S_5$'tir.* A5 cildinden iki olgu alırız. Birincisi, $f$ beşinci dereceden indirgenemez bir polinom olduğundan Galois grubu $G$'nin mertebesi 5'e bölünür. İkincisi, karmaşık eşlenik alma kökleri köklere gönderir ve her rasyonel bağıntıyı korur, dolayısıyla $G$'nin bir elemanını verir. Cauchy teoremi (@thm:act-cauchy) gereğince $G$'nin mertebesi 5 olan bir elemanı vardır ve bu eleman $S_5$ içinde bir 5-devirdir. Karmaşık eşlenik alma üç gerçek kökü sabit tutar ve diğer ikisinin yerini değiştirir, yani bir transpozisyondur. Bir 5-devir ve bir transpozisyon $S_5$'i üretir (@exr:solv-generate-s5), dolayısıyla $G = S_5$ olur.

@thm:solv-sn gereğince $S_5$ çözülebilir değildir. Galois teoremine göre $x^5 - 4x + 2$ polinomunun kökleri, rasyonel sayılardan başlayarak $+$, $-$, $\times$, $\div$ ve köklü ifadelerle yazılamaz. Engel, türetilmiş serinin aşamadığı basit grup $A_5 = S_5'$'tür.

::: check chk:solv-galois
1. Eisenstein ölçütünü kullanarak $x^5 - 6x + 3$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin.
2. $x^5 - 6x + 3$ polinomunun kaç gerçek kökü vardır? Polinomun türevinin sıfırlarındaki değerlerini kullanın.
3. Dördüncü dereceden bir polinomun Galois grubu neden çözülebilir olmak zorundadır?
:::
