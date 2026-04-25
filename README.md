import pygame
import sys

# Ayarlar ve Sabitler
GENISLIK, YUKSEKLIK = 800, 600
FPS = 60
HIZ = 7

# Renkler
RENK_ASFALT = (45, 52, 54)
RENK_ARABA = (9, 132, 227)
RENK_SERIT = (253, 203, 110)

class Araba:
    def __init__(self):
        self.genislik = 40
        self.yukseklik = 70
        self.x = GENISLIK // 2 - self.genislik // 2
        self.y = YUKSEKLIK - 120
        self.rect = pygame.Rect(self.x, self.y, self.genislik, self.yukseklik)

    def hareket_ettir(self, tuslar):
        if tuslar[pygame.K_w] and self.rect.top > 0:
            self.rect.y -= HIZ
        if tuslar[pygame.K_s] and self.rect.bottom < YUKSEKLIK:
            self.rect.y += HIZ
        if tuslar[pygame.K_a] and self.rect.left > 0:
            self.rect.x -= HIZ
        if tuslar[pygame.K_d] and self.rect.right < GENISLIK:
            self.rect.x += HIZ

    def ciz(self, ekran):
        pygame.draw.rect(ekran, RENK_ARABA, self.rect)

def main():
    pygame.init()
    ekran = pygame.display.set_mode((GENISLIK, YUKSEKLIK))
    pygame.display.set_caption("Simple WASD Car Game")
    saat = pygame.time.Clock()

    oyuncu_araba = Araba()

    while True:
        for olay in pygame.event.get():
            if olay.type == pygame.QUIT:
                pygame.quit()
                sys.exit()

        # Mantık
        tuslar = pygame.key.get_pressed()
        oyuncu_araba.hareket_ettir(tuslar)

        # Çizim
        ekran.fill(RENK_ASFALT)
        # Yol şeridi çizimi
        pygame.draw.rect(ekran, RENK_SERIT, (GENISLIK // 2 - 5, 0, 10, YUKSEKLIK))
        
        oyuncu_araba.ciz(ekran)

        pygame.display.flip()
        saat.tick(FPS)

if __name__ == "__main__":
    main()
