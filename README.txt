G·N·H CHOCOLATES - NFC TAP PAGE

GitHub pe upload karo (yeh 2 files, repo ke root mein):
  - index.html
  - contact.vcf

DETAILS (pehle se bhare hue):
  Harmeet Singh, +44 7860 598600, WhatsApp order button

INSTAGRAM ADD KARNA:
index.html mein "EDIT ONLY THIS BLOCK" wala CONFIG dhoondo:
  instagram: ""   ->   instagram: "aapka_handle"   (bina @ ke)
Jab tak khali hai, Instagram buttons WhatsApp par le jaate hain.
contact.vcf mein bhi yeh line add kar sakte ho:
  X-SOCIALPROFILE;TYPE=instagram:https://www.instagram.com/aapka_handle/

ASLI CINEMATIC "CHOCOLATE BANANE" VIDEOS LAGANA:
1. (Ho gaya) 5 clips pehle se daale hue hain: chop, melt, mould, pour, bar.mp4
   mould me bharna, gift box packing. Vertical (9:16) best hai.
2. Naam do: melt.mp4, pour.mp4, mould.mp4, box.mp4 (har file 5 MB se kam rakho)
3. index.html ke saath upload karo, aur CONFIG mein likho:
     heroVideos: ["melt.mp4","pour.mp4","mould.mp4","box.mp4"],
Page clips ek ke baad ek, soft fade ke saath chalayega (film jaisa).
Jab tak video load ho raha hai, animated chocolate pour dikhega.

Steps:
1. GitHub pe naya repo, jaise tag_gnh
2. index.html aur contact.vcf upload karo
3. Settings > Pages > Deploy from a branch > main / root > Save
4. Link: https://<github-user>.github.io/tag_gnh/
5. Yeh link NFC chip pe likho (NFC Tools app > Write > URL)
