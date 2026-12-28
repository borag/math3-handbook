---
title: Testin cevapları
source: content/C9-cryptography/99-back/01-c9-answers.md
source_hash: "12040b38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:c9-are-you-ready testinin cevaplarıdır. Her cevaptan sonra parantez içinde, o beceriyi öğreten kısım ve onun ana sonucunun etiketi vardır. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Fermat'nın küçük teoremi gereğince $3^6 \equiv 1 \pmod 7$'dir. $100 = 6 \cdot 16 + 4$ olduğundan $3^{100} \equiv 3^4 = 81 \equiv 4 \pmod 7$ elde ederiz. (F1, Kısım 9.5, @thm:fermat-little ve T1, Kısım 1.7, @alg:zn-power-mod.)
2. $2, 7, 12, 17, 22, 27, 32$ sayıları $5$ modülünde $2$'dir. Yalnızca $17$, $7$ modülünde $3$'tür, bu yüzden $x = 17$'dir. (T1, Kısım 1.4, @thm:zn-crt-map.)
3. Mertebe $\varphi(11) = 10$'u böler. $11$ modülünde $2^2 = 4$ ve $2^5 = 32 \equiv -1$'dir, bu yüzden mertebe $1$, $2$ ya da $5$ değildir. Mertebe $10$'dur ve $2$, $11$ modülünde bir ilkel köktür. (T1, Kısım 2.1, @def:ord-order, @prop:ord-divides.)
4. $3^{(13 - 1)/2} = 3^6 = 27^2 \equiv 1^2 = 1 \pmod{13}$'tür, bu yüzden $3$ bir karedir. $4^2 = 16 \equiv 3$ ve $9 \equiv -4$ olduğundan karekökleri $4$ ve $9$'dur. (T1, Kısım 3.2, @thm:qres-euler-criterion.)
5. $(0, 1) + (2, 1)$ için eğim $\lambda = 0$'dır. Demek ki $x_3 = 0 - 0 - 2 \equiv 3$ ve $y_3 = \lambda(0 - 3) - 1 \equiv 4$'tür; toplam $(3, 4)$'tür. $2(0, 1)$ için eğim $\lambda = 1/2 \equiv 3$'tür. Demek ki $x_3 = 9 \equiv 4$ ve $y_3 = 3(0 - 4) - 1 = -13 \equiv 2$'dir; noktanın iki katı $(4, 2)$'dir. (T4, Kısım 2.2, @prop:glaw-formulas.)
6. $x = 0, 1, 6$'da sağ taraf $0$'dır ve her birinde bir nokta vardır. $x = 4$ ve $x = 5$'te sağ taraf $4$ ve $1$'dir; bunlar karedir ve her birinde iki nokta vardır. $x = 2$ ve $x = 3$'te $6$ ve $3$'tür; bunlar $7$ modülünde kare değildir. $O$ ile $3 + 4 + 1 = 8$ nokta vardır. $p \equiv 3 \pmod 4$ için olması gerektiği gibi bu $p + 1$'dir. (T4, Kısım 6.5, @prop:ecff-x3-minus-x.)
7. Nokta sayısının $102$'den farkı en çok $2\sqrt{101} = 20.0998$'dir. Demek ki $82$ ile $122$ arasındadır. (T4, Kısım 6.3, @thm:ecff-hasse.)
8. $m = 1$, $k = 0$ ya da $m = 0$, $k = 1$ olduğunda $c$ biti $1$'dir. Bu olayların olasılıkları $0.3 \cdot 0.6 = 0.18$ ve $0.7 \cdot 0.4 = 0.28$'dir. Demek ki cevap $0.18/0.46 = 0.391304$'tür. $c$'yi görmeden önce olasılık $0.3$'tü, bu yüzden bu tek kullanımlık anahtar bir şeyi ele verir. (P1, Kısım 2.2, @thm:bayes.)
9. $X$'in ortalaması $50$, varyansı $100 \cdot \frac14 = 25$'tir. Demek ki sınır $25/10^2 = \frac14$'tür. (P1, Kısım 4.6, @thm:chebyshev-inequality.)
10. Farkların toplamının yarısıdır: $\frac12 \left( \frac16 + \frac1{12} + \frac1{12} \right) = \frac16$. (P1, Kısım 12.7, @prop:markov-tv-formula.)
11. Çalıştırma sayısı $\frac14$ parametreli geometrik dağılıma sahiptir, bu yüzden ortalaması $4$'tür. İlk $8$ çalıştırmanın hepsi $(3/4)^8 = 0.100113$ olasılıkla başarısız olur. (P1, Kısım 5.2, @prop:dl-geometric-mean-variance.)
12. $\alpha + \alpha = 0$ olduğundan $\alpha(\alpha + 1) = \alpha^2 + \alpha = (\alpha + 1) + \alpha = 1$'dir. Ayrıca $(\alpha + 1)^2 = \alpha^2 + 1 = \alpha$'dır. (A5, Kısım 5.1, @ex:ffld-f4.)
13. $1, 3, 5$ ve $7$ olmak üzere dört kökü vardır. Bir cisimde ve herhangi bir tamlık bölgesinde derecesi $2$ olan bir polinomun en çok $2$ kökü vardır. $2 \cdot 4 = 0$ olduğundan $\mathbb{Z}/8\mathbb{Z}$ bir tamlık bölgesi değildir. (A4, Kısım 3.1, @prop:idom-roots.)
14. İndeks, determinantın mutlak değeridir: $4 \cdot 3 - 1 \cdot 1 = 11$. (A3, Kısım 8.4, @prop:fab-index-det.)
15. İç çarpım $7$ ve $4^2 + 1^2 = 17$ olduğundan izdüşüm $\frac{7}{17}(4, 1)$'dir. Sonuç, uzunluğu $\frac{11}{17}\sqrt{17} = 2.667892$ olan $\left( -\frac{11}{17}, \frac{44}{17} \right)$'dir. $\sqrt{17}$ ile çarpımı, soru 14'ün determinantı olan $11$'dir. (A1, Kısım 10.5, @alg:gram-schmidt.)
