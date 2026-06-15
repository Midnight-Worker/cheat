zeig mir die wichtigsten funtionen von pygame zum starten

Ich gebe dir eine kompakte Startübersicht: erst das Grundgerüst, dann die wichtigsten Pygame-Funktionen nach Aufgabe sortiert.

Nachgedacht für einige wenige Sekunden

Hier ist die wichtigste **Pygame-Startausrüstung** für den Anfang.

## 1. Minimaler Spiel-Loop

``` python
import pygame

pygame.init()

screen = pygame.display.set_mode((800, 600))
pygame.display.set_caption("Mein erstes Pygame-Spiel")

clock = pygame.time.Clock()
running = True

while running:
    # 1. Events abfragen
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # 2. Spiellogik
    keys = pygame.key.get_pressed()

    # 3. Zeichnen
    screen.fill((30, 30, 30))
    pygame.draw.rect(screen, (255, 0, 0), (100, 100, 50, 50))

    # 4. Bildschirm aktualisieren
    pygame.display.flip()

    # 5. FPS begrenzen
    clock.tick(60)

pygame.quit()
```

Pygame arbeitet typischerweise mit einer Hauptschleife: Events lesen, Spiellogik ändern, Bildschirm neu zeichnen, FPS begrenzen. Die offizielle Doku listet dafür die Module `pygame.display`, `pygame.event`, `pygame.draw`, `pygame.font`, `pygame.sprite` usw.

------------------------------------------------------------------------

## 2. Fenster und Bildschirm

``` python
pygame.init()  
screen = pygame.display.set_mode((800, 600))  
pygame.display.set_caption("Titel")  
pygame.display.flip()  
pygame.display.update()
```

Wichtig:

``` python
screen.fill((0, 0, 0))
```

Damit löschst du den Bildschirm vor jedem neuen Zeichnen.

`screen` ist eine sogenannte **Surface**. Eine Surface ist in Pygame im Grunde eine Zeichenfläche oder ein Bildspeicher.

------------------------------------------------------------------------

## 3. Events: Tastatur, Maus, Fenster schließen

``` python
for event in pygame.event.get():  
if event.type == pygame.QUIT:  
running = False  
  
if event.type == pygame.KEYDOWN:  
if event.key == pygame.K_SPACE:  
print("Leertaste gedrückt")  
  
if event.type == pygame.MOUSEBUTTONDOWN:  
print("Maus geklickt:", event.pos)
```

Typische Events:

``` python
pygame.QUIT  
pygame.KEYDOWN  
pygame.KEYUP  
pygame.MOUSEBUTTONDOWN  
pygame.MOUSEBUTTONUP  
pygame.MOUSEMOTION
```

------------------------------------------------------------------------

## 4. Tastatur dauerhaft abfragen

Für Bewegung ist das oft besser als `KEYDOWN`:

``` python
keys = pygame.key.get_pressed()  
  
if keys[pygame.K_LEFT]:  
x -= 5  
if keys[pygame.K_RIGHT]:  
x += 5  
if keys[pygame.K_UP]:  
y -= 5  
if keys[pygame.K_DOWN]:  
y += 5
```

`KEYDOWN` ist gut für einmalige Aktionen, zum Beispiel Springen oder Schießen.  
`get_pressed()` ist gut für dauerhafte Bewegung.

------------------------------------------------------------------------

## 5. Zeichnen

``` python
pygame.draw.rect(screen, (255, 0, 0), (x, y, 50, 50))  
pygame.draw.circle(screen, (0, 255, 0), (400, 300), 30)  
pygame.draw.line(screen, (255, 255, 255), (0, 0), (800, 600), 3)
```

Farben sind RGB-Werte:

``` python
ROT = (255, 0, 0)  
GRUEN = (0, 255, 0)  
BLAU = (0, 0, 255)  
SCHWARZ = (0, 0, 0)  
WEISS = (255, 255, 255)
```

------------------------------------------------------------------------

## 6. Bilder laden und anzeigen

``` python
player_image = pygame.image.load("player.png").convert_alpha()  
  
screen.blit(player_image, (x, y))
```

Merken:

``` python
blit()
```

heißt: ein Bild auf eine Surface zeichnen.

------------------------------------------------------------------------

## 7. Rechtecke und Kollisionen

``` python
player_rect = pygame.Rect(100, 100, 50, 50)  
enemy_rect = pygame.Rect(300, 100, 50, 50)  
  
if player_rect.colliderect(enemy_rect):  
print("Kollision!")
```

Sehr wichtig für Spiele:

``` python
rect.x  
rect.y  
rect.width  
rect.height  
rect.center  
rect.topleft  
rect.move()  
rect.colliderect()
```

Pygame nutzt `Rect`-Objekte, um rechteckige Bereiche zu speichern und zu verändern.

------------------------------------------------------------------------

## 8. Zeit und FPS

``` python
clock = pygame.time.Clock()  
  
while running:  
dt = clock.tick(60)
```

`tick(60)` begrenzt das Spiel ungefähr auf 60 FPS.

Für einfache Spiele reicht meistens:

``` python
clock.tick(60)
```

Für saubere Bewegung kannst du später mit Delta-Time arbeiten:

``` python
dt = clock.tick(60) / 1000  
x += speed * dt
```

Pygame-Zeitwerte werden in Millisekunden gemessen.

------------------------------------------------------------------------

## 9. Text anzeigen

``` python
font = pygame.font.Font(None, 36)  
text = font.render("Hallo Pygame!", True, (255, 255, 255))  
  
screen.blit(text, (50, 50))
```

------------------------------------------------------------------------

## 10. Sounds und Musik

``` python
pygame.mixer.init()  
  
sound = pygame.mixer.Sound("jump.wav")  
sound.play()
```

Musik:

``` python
pygame.mixer.music.load("music.mp3")  
pygame.mixer.music.play(-1)
```

`-1` bedeutet: in Endlosschleife abspielen.

------------------------------------------------------------------------

## 11. Sprites

Für größere Spiele später sehr nützlich:

``` python
class Player(pygame.sprite.Sprite):
    def __init__(self):
        super().__init__()
        self.image = pygame.Surface((50, 50))
        self.image.fill((255, 0, 0))
        self.rect = self.image.get_rect()
        self.rect.x = 100
        self.rect.y = 100

    def update(self):
        self.rect.x += 1


player = Player()
all_sprites = pygame.sprite.Group()
all_sprites.add(player)

all_sprites.update()
all_sprites.draw(screen)
```

Das `pygame.sprite`-Modul enthält Klassen für Sprites und Gruppen, um Spielobjekte einfacher zu verwalten.

------------------------------------------------------------------------

## Die wichtigsten Funktionen auf einen Blick

``` python
pygame.init()
pygame.quit()

pygame.display.set_mode()
pygame.display.set_caption()
pygame.display.flip()
pygame.display.update()

pygame.event.get()

pygame.key.get_pressed()

pygame.draw.rect()
pygame.draw.circle()
pygame.draw.line()

pygame.image.load()
screen.blit()

pygame.Rect()
rect.colliderect()

pygame.time.Clock()
clock.tick()

pygame.font.Font()
font.render()

pygame.mixer.Sound()
sound.play()

pygame.sprite.Sprite
pygame.sprite.Group
```

Für deinen Start würde ich diese Reihenfolge empfehlen:

**Fenster → Event-Loop → Rechteck bewegen → Kollision → Bild statt Rechteck → Sprite-Klasse.**

## 1. SDL starten und beenden

``` c
SDL_Init(SDL_INIT_VIDEO);  
SDL_Init(SDL_INIT_VIDEO | SDL_INIT_AUDIO | SDL_INIT_GAMECONTROLLER);  
  
SDL_Quit();
```

Fehler abfragen:

``` c
printf("SDL Fehler: %s\n", SDL_GetError());
```

------------------------------------------------------------------------

## 2. Fenster erstellen

``` c
SDL_Window* window = SDL_CreateWindow(  
"Mein SDL2 Spiel",  
SDL_WINDOWPOS_CENTERED,  
SDL_WINDOWPOS_CENTERED,  
800,  
600,  
SDL_WINDOW_SHOWN  
);
```

Fenster wieder löschen:

``` c
SDL_DestroyWindow(window);
```

Nützliche Flags:

``` c
SDL_WINDOW_SHOWN  
SDL_WINDOW_RESIZABLE  
SDL_WINDOW_FULLSCREEN  
SDL_WINDOW_FULLSCREEN_DESKTOP
```

------------------------------------------------------------------------

## 3. Renderer erstellen

``` c
SDL_Renderer* renderer = SDL_CreateRenderer(  
window,  
-1,  
SDL_RENDERER_ACCELERATED | SDL_RENDERER_PRESENTVSYNC  
);
```

Renderer löschen:

``` c
SDL_DestroyRenderer(renderer);
```

Wichtige Flags:

``` c
SDL_RENDERER_ACCELERATED  
SDL_RENDERER_SOFTWARE  
SDL_RENDERER_PRESENTVSYNC
```

------------------------------------------------------------------------

## 4. Hauptschleife / Game Loop

``` c
bool running = true;
SDL_Event event;

while (running) {
    while (SDL_PollEvent(&event)) {
        if (event.type == SDL_QUIT) {
            running = false;
        }
    }

    // Spiellogik hier

    SDL_SetRenderDrawColor(renderer, 30, 30, 30, 255);
    SDL_RenderClear(renderer);

    // Zeichnen hier

    SDL_RenderPresent(renderer);
}
```

Das ist das SDL2-Grundprinzip:

**Events lesen → Logik berechnen → Bildschirm löschen → zeichnen → anzeigen**

------------------------------------------------------------------------

## 5. Zeichnen

Hintergrundfarbe setzen:

``` c
SDL_SetRenderDrawColor(renderer, 30, 30, 30, 255);  
SDL_RenderClear(renderer);
```

Rechteck zeichnen:

``` c
SDL_Rect rect = {100, 100, 50, 50};  
  
SDL_SetRenderDrawColor(renderer, 255, 0, 0, 255);  
SDL_RenderFillRect(renderer, &rect);
```

Nur Rahmen zeichnen:

``` c
SDL_RenderDrawRect(renderer, &rect);
```

Linie zeichnen:

``` c
SDL_RenderDrawLine(renderer, 0, 0, 800, 600);
```

Punkt zeichnen:

``` c
SDL_RenderDrawPoint(renderer, 400, 300);
```

Bildschirm aktualisieren:

``` c
SDL_RenderPresent(renderer);
```

------------------------------------------------------------------------

## 6. Events / Eingabe

Event-Schleife:

``` c
SDL_Event event;  
  
while (SDL_PollEvent(&event)) {  
    if (event.type == SDL_QUIT) {  
        running = false;  
    }  
}
```

Tastendruck:

``` c
if (event.type == SDL_KEYDOWN) {  
    if (event.key.keysym.sym == SDLK_SPACE) {  
        printf("Leertaste gedrückt\n");  
    }  
}
```

Wichtige Events:

``` c
SDL_QUIT  
SDL_KEYDOWN  
SDL_KEYUP  
SDL_MOUSEBUTTONDOWN  
SDL_MOUSEBUTTONUP  
SDL_MOUSEMOTION  
SDL_WINDOWEVENT  
SDL_CONTROLLERBUTTONDOWN  
SDL_CONTROLLERAXISMOTION
```

------------------------------------------------------------------------

## 7. Tastatur dauerhaft abfragen

Für Bewegung ist das oft besser als einzelne `SDL_KEYDOWN`-Events:

``` c
const Uint8* keys = SDL_GetKeyboardState(NULL);

if (keys[SDL_SCANCODE_LEFT]) {
    x -= 5;
}

if (keys[SDL_SCANCODE_RIGHT]) {
    x += 5;
}
```

Wichtig:

``` c
SDLK_SPACE // Taste als Symbol  
SDL_SCANCODE_A // physische Taste auf der Tastatur
```

Für Steuerung im Spiel ist `SDL_GetKeyboardState()` meistens angenehmer.

------------------------------------------------------------------------

## 8. Maus abfragen

Mausposition:

``` c
int mouseX, mouseY;  
SDL_GetMouseState(&mouseX, &mouseY);
```

Maustaste prüfen:

``` c
Uint32 buttons = SDL_GetMouseState(&mouseX, &mouseY);

if (buttons & SDL_BUTTON(SDL_BUTTON_LEFT)) {
    printf("Linke Maustaste gedrückt\n");
}
```

------------------------------------------------------------------------

## 9. Rechtecke und Kollisionen

``` c
SDL_Rect player = {100, 100, 50, 50};
SDL_Rect enemy  = {300, 100, 50, 50};

if (SDL_HasIntersection(&player, &enemy)) {
    printf("Kollision!\n");
}
```

Weitere nützliche Rect-Funktionen:

``` c
SDL_HasIntersection()
SDL_IntersectRect()
SDL_UnionRect()
SDL_PointInRect()
SDL_RectEmpty()
SDL_RectEquals()
```

------------------------------------------------------------------------

## 10. Zeit und FPS

Millisekunden seit SDL-Start:

``` c
Uint32 time = SDL_GetTicks();
```

Pause:

``` c
SDL_Delay(16);
```

Einfache FPS-Begrenzung:

``` c
Uint32 frameStart = SDL_GetTicks();

// Spiel-Frame hier

Uint32 frameTime = SDL_GetTicks() - frameStart;

if (frameTime < 16) {
    SDL_Delay(16 - frameTime);
}
```

Für 60 FPS ungefähr:

``` c
1000 / 60 = 16 ms
```

------------------------------------------------------------------------

## 11. Bilder laden

SDL2 selbst kann BMP laden:

``` c
SDL_Surface* surface = SDL_LoadBMP("player.bmp");
SDL_Texture* texture = SDL_CreateTextureFromSurface(renderer, surface);

SDL_FreeSurface(surface);
```

Textur zeichnen:

``` c
SDL_Rect dst = {x, y, 64, 64};
SDL_RenderCopy(renderer, texture, NULL, &dst);
```

Textur löschen:

``` c
SDL_DestroyTexture(texture);
```

Für PNG, JPG usw. brauchst du meist **SDL2_image**:

``` c
#include <SDL_image.h>

IMG_Init(IMG_INIT_PNG);

SDL_Texture* texture = IMG_LoadTexture(renderer, "player.png");

IMG_Quit();
```

------------------------------------------------------------------------

## 12. Text anzeigen

Für Text brauchst du **SDL2_ttf**:

``` c
#include <SDL_ttf.h>

TTF_Init();

TTF_Font* font = TTF_OpenFont("arial.ttf", 24);

SDL_Color white = {255, 255, 255, 255};

SDL_Surface* textSurface =
    TTF_RenderUTF8_Blended(font, "Hallo SDL2!", white);

SDL_Texture* textTexture =
    SDL_CreateTextureFromSurface(renderer, textSurface);

SDL_FreeSurface(textSurface);
```

Text zeichnen:

``` c
SDL_Rect dst = {50, 50, 200, 40};
SDL_RenderCopy(renderer, textTexture, NULL, &dst);
```

Aufräumen:

``` c
SDL_DestroyTexture(textTexture);
TTF_CloseFont(font);
TTF_Quit();
```

------------------------------------------------------------------------

## 13. Sound

Für Sound nimmt man häufig **SDL2_mixer**:

``` c
#include <SDL_mixer.h>

Mix_OpenAudio(44100, MIX_DEFAULT_FORMAT, 2, 2048);

Mix_Chunk* sound = Mix_LoadWAV("jump.wav");
Mix_PlayChannel(-1, sound, 0);
```

Musik:

``` c
Mix_Music* music = Mix_LoadMUS("music.ogg");
Mix_PlayMusic(music, -1);
```

Aufräumen:

``` c
Mix_FreeChunk(sound);
Mix_FreeMusic(music);
Mix_CloseAudio();
```

------------------------------------------------------------------------

## 14. Gamecontroller

SDL starten:

``` c
SDL_Init(SDL_INIT_VIDEO | SDL_INIT_GAMECONTROLLER);
```

Controller öffnen:

``` c
SDL_GameController* controller = SDL_GameControllerOpen(0);
```

Button abfragen:

``` c
if (SDL_GameControllerGetButton(controller, SDL_CONTROLLER_BUTTON_A)) {
    printf("A gedrückt\n");
}
```

Achse abfragen:

``` c
Sint16 xAxis = SDL_GameControllerGetAxis(
    controller,
    SDL_CONTROLLER_AXIS_LEFTX
);
```

Schließen:

``` c
SDL_GameControllerClose(controller);
```

------------------------------------------------------------------------

## 15. Aufräumen

Wichtig: Ressourcen am Ende freigeben.

``` c
SDL_DestroyTexture(texture);
SDL_DestroyRenderer(renderer);
SDL_DestroyWindow(window);

SDL_Quit();
```

Faustregel:

``` c
Create  -> Destroy
Load    -> Free / Destroy
Init    -> Quit
Open    -> Close
```

Beispiele:

``` c
SDL_CreateWindow()          -> SDL_DestroyWindow()
SDL_CreateRenderer()        -> SDL_DestroyRenderer()
SDL_CreateTextureFromSurface() -> SDL_DestroyTexture()
SDL_LoadBMP()               -> SDL_FreeSurface()
SDL_Init()                  -> SDL_Quit()

IMG_Init()                  -> IMG_Quit()
TTF_Init()                  -> TTF_Quit()
Mix_OpenAudio()             -> Mix_CloseAudio()
```

------------------------------------------------------------------------

# Wichtigste SDL2-Funktionen auf einen Blick

``` c
SDL_Init()
SDL_Quit()
SDL_GetError()

SDL_CreateWindow()
SDL_DestroyWindow()

SDL_CreateRenderer()
SDL_DestroyRenderer()

SDL_SetRenderDrawColor()
SDL_RenderClear()
SDL_RenderPresent()

SDL_RenderFillRect()
SDL_RenderDrawRect()
SDL_RenderDrawLine()
SDL_RenderDrawPoint()

SDL_PollEvent()
SDL_GetKeyboardState()
SDL_GetMouseState()

SDL_GetTicks()
SDL_Delay()

SDL_LoadBMP()
SDL_CreateTextureFromSurface()
SDL_RenderCopy()
SDL_DestroyTexture()

SDL_HasIntersection()

SDL_GameControllerOpen()
SDL_GameControllerGetButton()
SDL_GameControllerGetAxis()
SDL_GameControllerClose()
```

## Sinnvolle Lernreihenfolge

**Fenster → Renderer → Game Loop → Events → Rechteck bewegen → Kollision → Bild/Textur → Controller → Sound**

Für dein GPI Case 2 wäre besonders interessant:

``` c
SDL_GameControllerOpen()
SDL_GameControllerGetButton()
SDL_GameControllerGetAxis()
```

weil die Buttons ja als Xbox-Controller erkannt werden.
