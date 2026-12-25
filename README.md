# Happy-new-year-

"""
Golden Willow | Fireworks Night  -  cinematic edition
=====================================================

Same 1000 x 750 scene as before (stars, skyline, suspension bridge, river),
with colourful, physically-driven fireworks and a calm, reflective river.

Controls
    SPACE   launch an extra firework
    ESC     quit

How it is built (performance notes)
    * The skyline + bridge + river base are drawn ONCE into a surface and
      blitted every frame (the original redrew ~2000 shapes per frame).
    * Fireworks are drawn BEHIND that surface, so sparks that fall below the
      skyline naturally disappear behind the buildings.
    * Luminous trails come from two persistent "trail" surfaces that are faded
      a little every frame (cheap, and the trail colour cools gold -> amber).
    * Glow sprites are pre-built once per colour / size / brightness level.
    * The river is a few small surfaces composed with horizontal wave offsets.
"""

import math
import os
import random

import pygame

pygame.init()

# ---------------- SETTINGS ----------------

WIDTH, HEIGHT = 1000, 750
FPS = 60

HORIZON = 665                   # bridge deck / river edge (unchanged)
WATER_H = HEIGHT - HORIZON      # river height (unchanged)

# ---- window position: centre-এ না খুলে একটু সাইডে খুলবে ----
WINDOW_SIDE = "right"    # "left" অথবা "right"
SIDE_SHIFT = 0.35        # 0.0 = একদম কোনায়, 0.5 = ঠিক মাঝখানে


def _side_window_pos(width, height, side, shift):
    try:
        dw, dh = pygame.display.get_desktop_sizes()[0]
    except Exception:
        info = pygame.display.Info()
        dw, dh = info.current_w, info.current_h

    free_x = max(0, dw - width)
    x = int(free_x * (shift if side == "left" else 1.0 - shift))
    y = max(0, (dh - height) // 2)          # উপর-নিচে আগের মতোই মাঝখানে
    return x, y


os.environ["SDL_VIDEO_WINDOW_POS"] = "%d,%d" % _side_window_pos(
    WIDTH, HEIGHT, WINDOW_SIDE, SIDE_SHIFT
)

screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Golden Willow | Fireworks Night")

clock = pygame.time.Clock()

BLACK = (3, 4, 12)
GOLD = (255, 220, 130)
WHITE = (255, 255, 235)

ADD = pygame.BLEND_RGB_ADD
SUB = pygame.BLEND_RGB_SUB
MULT = pygame.BLEND_RGB_MULT

TAU = math.tau
rnd = random.random
uni = random.uniform
rint = random.randint

# ---------------- FIREWORK COLOUR PALETTE ----------------

AMBER = (255, 165, 60)
ORANGE = (255, 120, 35)
RED = (255, 50, 60)
PINK = (255, 105, 185)
MAGENTA = (255, 50, 220)
PURPLE = (175, 85, 255)
VIOLET = (130, 100, 255)
ELECTRIC = (45, 115, 255)
CYAN = (50, 235, 255)
EMERALD = (40, 235, 125)
LIME = (170, 255, 80)
SILVER = (210, 225, 250)
ICE = (160, 210, 255)

# (main colour, secondary colour, bright centre colour)
COMBOS = {
    "gold": (GOLD, AMBER, WHITE),
    "blue": (ELECTRIC, CYAN, SILVER),
    "redgold": (RED, GOLD, WHITE),
    "violet": (PURPLE, PINK, WHITE),
    "emerald": (EMERALD, LIME, WHITE),
    "orange": (ORANGE, GOLD, WHITE),
    "magenta": (MAGENTA, CYAN, WHITE),
    "ice": (CYAN, ICE, SILVER),
    "rose": (PINK, VIOLET, WHITE),
    "silver": (SILVER, ICE, WHITE),
}

MULTI_COLORS = [GOLD, RED, ELECTRIC, CYAN, EMERALD, PURPLE, PINK, ORANGE]

# ---------------- STARS ----------------

stars = []

for _ in range(220):
    stars.append([
        random.randint(0, WIDTH),
        random.randint(0, 570),
        random.uniform(0.5, 2),
        random.randint(100, 255)
    ])


def draw_stars():
    for star in stars:
        x, y, size, brightness = star

        brightness += random.choice([-3, -1, 0, 1, 3])
        brightness = max(80, min(255, brightness))
        star[3] = brightness

        color = (brightness, brightness, brightness)

        pygame.draw.circle(
            screen, color, (int(x), int(y)), max(1, int(size))
        )


# ---------------- CITY ----------------

buildings = []


def _generate_buildings():
    bx = 0

    while bx < WIDTH:
        w = random.randint(20, 55)
        h = random.randint(35, 105)

        buildings.append((bx, 660 - h, w, h))
        bx += w + random.randint(3, 9)


_generate_buildings()

WINDOW_COLORS = [
    (255, 210, 120),
    (180, 210, 255),
    (255, 245, 190)
]

window_lights = []      # remembered so the river can reflect them
bridge_lights = []


def draw_city(surf):
    for bx, by, bw, bh in buildings:

        pygame.draw.rect(surf, (8, 12, 22), (bx, by, bw, bh))

        for wx in range(bx + 5, bx + bw - 3, 9):
            for wy in range(by + 7, by + bh - 4, 12):

                if random.random() < 0.04:
                    continue

                color = random.choice(WINDOW_COLORS)

                pygame.draw.rect(surf, color, (wx, wy, 3, 4))
                window_lights.append((wx, wy, color))


# ---------------- BRIDGE ----------------

def draw_bridge(surf):

    water_y = HORIZON

    # Bridge road
    pygame.draw.line(
        surf, (110, 125, 145),
        (0, water_y), (WIDTH, water_y), 3
    )

    # Bridge towers
    towers = [160, 840]

    for tx in towers:

        pygame.draw.line(
            surf, (155, 175, 200),
            (tx, 665), (tx, 475), 4
        )

        pygame.draw.line(
            surf, (100, 120, 150),
            (tx - 12, 665), (tx, 475), 2
        )

        pygame.draw.line(
            surf, (100, 120, 150),
            (tx + 12, 665), (tx, 475), 2
        )

        # Tower light
        pygame.draw.circle(
            surf, (255, 70, 70),
            (tx, 475), 4
        )

        # Cable wires
        for i in range(-8, 9):

            end_x = tx + i * 35
            end_x = max(0, min(WIDTH, end_x))

            pygame.draw.line(
                surf,
                (100, 115, 145),
                (tx, 480),
                (end_x, 665),
                1
            )

    # Bridge lights
    for lx in range(0, WIDTH, 8):

        ly = 657 + random.randint(-2, 2)
        bridge_lights.append((lx, ly))

        pygame.draw.circle(surf, (255, 225, 155), (lx, ly), 2)


# ---------------- RIVER (static base) ----------------

def draw_water_base(surf):

    pygame.draw.rect(
        surf, (5, 8, 17),
        (0, 665, WIDTH, HEIGHT - 665)
    )


# ---------------- STATIC FOREGROUND ----------------
# City + bridge + river base are identical every frame, so they are drawn
# once.  A colour key makes the sky transparent so the fireworks (drawn
# first) show through, and sparks falling low go behind the skyline.

KEY = (255, 0, 255)
FG_TOP = 465            # nothing of the scenery exists above this row


def build_foreground():
    surf = pygame.Surface((WIDTH, HEIGHT))
    surf.fill(KEY)

    draw_city(surf)
    draw_bridge(surf)
    draw_water_base(surf)

    surf = surf.convert()
    surf.set_colorkey(KEY, pygame.RLEACCEL)
    return surf


foreground = build_foreground()

# ---------------- RIVER REFLECTION LAYERS ----------------

REFL_K = 0.15           # how much the mirrored sky is compressed in the river
BAND = 2                # height of the horizontal strips that wobble
NBANDS = WATER_H // BAND + 1


def _dim(color, k):
    return (int(color[0] * k), int(color[1] * k), int(color[2] * k))


def build_static_reflection():
    """Soft, elongated, broken reflections of skyline windows, bridge lights,
    tower and tower beacon.  Drawn once; animated by the wobble at runtime."""

    surf = pygame.Surface((WIDTH, WATER_H))
    surf.fill((0, 0, 0))
    line = pygame.draw.line

    # skyline windows (very dim, just under the horizon)
    for wx, wy, color in window_lights:
        ly = (HORIZON - wy) * REFL_K
        if ly >= WATER_H - 2:
            continue
        k = 0.24 * uni(0.55, 1.0)
        L = rint(1, 3)
        cx = wx + 1
        line(surf, _dim(color, k), (cx - L, ly), (cx + L, ly))

    # bridge lights: vertical columns of broken, fading dashes
    for lx, _ly in bridge_lights:
        n = rint(6, 11)
        yy = rint(1, 2)
        for i in range(n):
            f = (1.0 - i / n) ** 1.3
            br = 0.62 * f * uni(0.55, 1.0)
            L = max(1, int(uni(1, 4) * (0.6 + 0.8 * f)))
            cx = lx + rint(-1, 1)
            line(surf, _dim((255, 225, 155), br),
                 (cx - L, yy), (cx + L, yy))
            yy += rint(2, 4)

    # towers and their red beacons
    for tx in (160, 840):
        base_y = int((HORIZON - 475) * REFL_K)
        line(surf, (34, 40, 52), (tx, 1), (tx, base_y), 2)
        for i in range(5):
            br = 0.7 * (1.0 - i / 5)
            L = 3 - (i // 2)
            line(surf, _dim((255, 70, 70), br),
                 (tx - L, base_y + i * 2), (tx + L, base_y + i * 2))

    return surf.convert()


def build_glints():
    """Sparse, faint, slightly warm / cool glints that drift sideways.
    Twice as wide as the screen so it can scroll seamlessly."""

    surf = pygame.Surface((WIDTH * 2, WATER_H))
    surf.fill((0, 0, 0))
    line = pygame.draw.line
    tones = [(255, 235, 190), (170, 200, 255), (255, 255, 235)]

    for _ in range(170):
        gx = rint(0, WIDTH - 1)
        gy = rint(1, WATER_H - 1)
        L = rint(3, 16)
        br = uni(0.10, 0.34) * (0.55 + 0.45 * gy / WATER_H)
        color = _dim(random.choice(tones), br)
        for off in (0, WIDTH):
            line(surf, color, (gx + off, gy), (gx + off + L, gy))

    return surf.convert()


static_refl = build_static_reflection()
glint_wide = build_glints()

water_fx = pygame.Surface((WIDTH, WATER_H)).convert()
refl_buf = pygame.Surface((WIDTH, WATER_H)).convert()      # live sparks mirrored

# ---------------- GLOW SPRITES ----------------
# Soft, concentrated halos.  One grey "shape" per size; coloured + dimmed
# copies are created once per (colour, size) and reused forever.

GLOW_RADII = (4, 6, 9, 48)      # small star / bright star / flare / burst flash
GLOW_LEVELS = 10


def _make_glow_bases():
    bases = []
    for r in GLOW_RADII:
        size = 2 * r + 1
        surf = pygame.Surface((size, size))
        for yy in range(size):
            for xx in range(size):
                d = math.hypot(xx - r, yy - r) / (r + 0.75)
                if d < 1.0:
                    g = int(255 * (1.0 - d) ** 2.0)
                    surf.set_at((xx, yy), (g, g, g))
        bases.append(surf.convert())
    return bases


GLOW_BASES = _make_glow_bases()
_glow_tables = {}


def glow_table(color, size):
    """List of GLOW_LEVELS sprites (index 0 = off) for a colour and size."""
    key = (color, size)
    tbl = _glow_tables.get(key)

    if tbl is None:
        base = GLOW_BASES[size]
        tbl = [None]

        for lv in range(1, GLOW_LEVELS):
            f = lv / (GLOW_LEVELS - 1)
            s = base.copy()
            s.fill(_dim(color, f), special_flags=MULT)
            tbl.append(s)

        _glow_tables[key] = tbl

    return tbl


def glow(x, y, color, size, level=GLOW_LEVELS - 1):
    """Additive glow at (x, y).  size = 0..3 (index into GLOW_RADII)."""
    spr = glow_table(color, size)[level]

    if spr is not None:
        r = GLOW_RADII[size]
        screen.blit(spr, (int(x) - r, int(y) - r), special_flags=ADD)


# Wide soft light that gently tints the night sky around each burst, and a
# flat shimmering ellipse for the burst's reflection on the river.

LIGHT_R = 190


def _make_light_base():
    surf = pygame.Surface((LIGHT_R * 2, LIGHT_R * 2), pygame.SRCALPHA)

    for r in range(LIGHT_R, 0, -2):
        a = int(255 * (1.0 - r / LIGHT_R) ** 2.4)
        pygame.draw.circle(surf, (255, 255, 255, a), (LIGHT_R, LIGHT_R), r)

    return surf.convert_alpha()


ELL_W, ELL_H = 340, 40


def _make_ellipse_base():
    surf = pygame.Surface((ELL_W, ELL_H), pygame.SRCALPHA)

    for yy in range(ELL_H):
        vy = (yy + 0.5 - ELL_H / 2) / (ELL_H / 2)
        row = max(0.0, 1.0 - vy * vy) ** 1.1 * uni(0.5, 1.0)

        for xx in range(ELL_W):
            vx = (xx + 0.5 - ELL_W / 2) / (ELL_W / 2)
            a = max(0.0, 1.0 - vx * vx) ** 1.7 * row
            surf.set_at((xx, yy), (255, 255, 255, int(255 * a)))

    return surf.convert_alpha()


LIGHT_BASE = _make_light_base()
ELLIPSE_BASE = _make_ellipse_base()
_tinted = {}


def tinted(kind, base, color):
    key = (kind, color)
    spr = _tinted.get(key)

    if spr is None:
        spr = base.copy()
        spr.fill(color, special_flags=MULT)
        _tinted[key] = spr

    return spr


# ---------------- TRAIL SURFACES ----------------
# Every particle draws a short line segment (previous -> current position)
# into one of these.  They are faded a little each frame, which produces
# smooth luminous trails.  Subtractive fading also makes colours "cool":
# gold -> amber -> deep orange, blue -> deeper blue, etc.

buf_short = pygame.Surface((WIDTH, HORIZON)).convert()     # fine star trails
buf_long = pygame.Surface((WIDTH, HORIZON)).convert()      # long willow trails

SHORT_FADE = (16, 16, 16)
LONG_FADE = (4, 4, 4)
REFL_FADE = (22, 22, 22)

# ---------------- FIREWORK PARTICLE ----------------

KILL_Y = HORIZON - 3
MAX_PARTICLES = 1500

particles = []
rockets = []
flashes = []

frame = 0


class Particle:

    __slots__ = (
        "x", "y", "vx", "vy", "drag", "grav", "life", "inv", "base",
        "col", "col2", "tbl", "tbl2", "gr", "gsz", "sw", "trail", "w",
        "twk", "twt", "shed", "refl", "rl"
    )

    def __init__(self, x, y, vx, vy, color, life, drag=0.965, grav=0.02,
                 trail=1, glow=-1, twk=0.0, twt=0.8, w=1, color2=None,
                 sw=0.4, base=1.0, shed=0.0, refl=-1):

        self.x = x
        self.y = y
        self.vx = vx
        self.vy = vy

        self.drag = drag            # air resistance (per frame)
        self.grav = grav            # gravity (px / frame^2)

        self.life = life
        self.inv = 1.0 / life
        self.base = base            # individual brightness

        self.col = color
        self.col2 = color2 if color2 is not None else color
        self.sw = sw                # remaining-life fraction where colour changes

        if glow >= 0:
            self.tbl = glow_table(color, glow)
            self.tbl2 = glow_table(self.col2, glow)
            self.gr = GLOW_RADII[glow]
        else:
            self.tbl = None
            self.tbl2 = None
            self.gr = 0

        self.gsz = glow
        self.trail = trail          # 0 none, 1 short trail, 2 long trail
        self.w = w
        self.twk = twk              # glitter amount
        self.twt = twt              # glitter starts when life fraction < twt
        self.shed = shed            # chance per frame to drop a tiny spark
        self.refl = refl            # -1 none, 0/1 = frame parity to reflect on
        self.rl = 1.5 + rnd() * 2.0


def update_particles():
    """Move, draw and recycle every particle in a single pass."""

    global particles

    par = frame & 1
    keep = []
    keep_append = keep.append
    spawned = []

    line = pygame.draw.line
    blit = screen.blit
    bs = buf_short
    bl = buf_long
    rb = refl_buf
    rn = random.random
    can_shed = len(particles) < MAX_PARTICLES

    for p in particles:

        life = p.life - 1

        if life <= 0:
            continue

        ox = p.x
        oy = p.y

        drag = p.drag
        vx = p.vx * drag
        vy = p.vy * drag + p.grav        # air resistance + gravity

        x = ox + vx
        y = oy + vy

        if y > KILL_Y or x < -40 or x > WIDTH + 40:
            continue

        p.life = life
        p.vx = vx
        p.vy = vy
        p.x = x
        p.y = y

        # remaining life 1 -> 0 ; brightness stays high, then eases out
        t = life * p.inv
        b = t * 2.4

        if b >= 1.0:
            b = 1.0
        else:
            b = b * b * (3.0 - 2.0 * b)

        b *= p.base

        c = p.col
        tbl = p.tbl

        if t < p.sw:                     # colour change (e.g. gold -> amber)
            c = p.col2
            tbl = p.tbl2
            p.col = c
            p.tbl = tbl
            p.sw = -1.0

        twk = p.twk

        if twk and t < p.twt:            # glitter
            r = rn()

            if r < twk:
                b *= 0.12 + rn() * 0.45
            elif r > 0.988:
                b = 1.0
                c = WHITE

                if tbl is not None:
                    tbl = glow_table(WHITE, p.gsz)

        col = (int(c[0] * b), int(c[1] * b), int(c[2] * b))

        tr = p.trail

        if tr == 1:
            line(bs, col, (ox, oy), (x, y), p.w)
        elif tr == 2:
            line(bl, col, (ox, oy), (x, y), p.w)

        if tbl is not None:
            lv = int(b * 9.99)

            if lv:
                gr = p.gr
                blit(tbl[lv], (int(x) - gr, int(y) - gr), special_flags=ADD)

        if p.refl == par:                # mirrored into the river
            ly = (HORIZON - y) * REFL_K

            if ly < WATER_H - 2:
                L = p.rl
                line(rb, (col[0] >> 1, col[1] >> 1, col[2] >> 1),
                     (x - L, ly), (x + L, ly))

        if p.shed and can_shed and t < 0.65 and rn() < p.shed:
            spawned.append(Particle(
                x, y, vx * 0.25 + uni(-0.35, 0.35), vy * 0.2 + uni(0.0, 0.5),
                c, rint(26, 52), drag=0.93, grav=0.035, trail=1,
                twk=0.3, twt=1.0, sw=-1.0, refl=-1
            ))

        keep_append(p)

    keep.extend(spawned)
    particles = keep


# ---------------- BURST LIGHT (sky tint + river reflection) ----------------

class Flash:

    __slots__ = ("x", "y", "color", "life", "max_life", "power", "phase")

    def __init__(self, x, y, color, life, power):
        self.x = x
        self.y = y
        self.color = color
        self.life = life
        self.max_life = life
        self.power = power
        self.phase = rnd() * TAU


def draw_sky_flashes():

    for f in flashes:

        k = f.life / f.max_life

        a = int(255 * 0.16 * f.power * k * k)

        if a > 1:
            spr = tinted("light", LIGHT_BASE, f.color)
            spr.set_alpha(a)
            screen.blit(spr, (int(f.x) - LIGHT_R, int(f.y) - LIGHT_R))

        age = f.max_life - f.life

        if age < 7:                      # brief white-hot flash of the shell
            glow(f.x, f.y, (255, 245, 225), 3, 9 - age)


def age_flashes():

    global flashes

    for f in flashes:
        f.life -= 1

    flashes = [f for f in flashes if f.life > 0]


# ---------------- FIREWORK CONSTRUCTION ----------------

def _dir(a, depth):
    """Unit-ish direction.  depth 0 = crisp flat ring, 1 = full sphere seen
    in projection (some stars land inside the ring, like a real shell)."""

    z = uni(-1.0, 1.0)
    r = math.sqrt(1.0 - z * z)
    s = 1.0 - depth + depth * r

    return math.cos(a) * s, math.sin(a) * s


def layer(x, y, n, v0, colors, colors2=None, depth=0.3, life=(90, 130),
          drag=(0.958, 0.968), grav=(0.014, 0.03), trail=1, glow=0, big=0.12,
          twk=0.1, twt=0.8, w=1, sw=0.42, shed=0.0, refl=0.3,
          spread=(0.9, 1.0), base=(0.8, 1.0)):
    """Spawn one ring / shell of n particles around (x, y)."""

    a0 = uni(0, TAU)
    choice = random.choice
    out = particles

    for i in range(n):

        a = a0 + TAU * i / n + uni(-0.02, 0.02)
        dx, dy = _dir(a, depth)
        sp = v0 * uni(*spread)

        c = choice(colors)
        c2 = choice(colors2) if colors2 else c

        g = glow
        pw = w

        if glow >= 0 and rnd() < big:    # a few larger, brighter stars
            g = min(glow + 1, 2)
            pw = 2

        out.append(Particle(
            x, y, dx * sp, dy * sp, c, rint(*life),
            drag=uni(*drag), grav=uni(*grav), trail=trail, glow=g,
            twk=twk, twt=twt, w=pw, color2=c2, sw=sw,
            base=uni(*base), shed=shed if rnd() < 0.4 else 0.0,
            refl=rint(0, 1) if rnd() < refl else -1
        ))


def sparkle(x, y, n, v0, colors, life=(45, 95), twk=0.35):
    """Fine glittering dust: tiny, slow, twinkling."""

    a0 = uni(0, TAU)
    choice = random.choice

    for i in range(n):

        a = a0 + uni(0, TAU)
        dx, dy = _dir(a, 0.9)
        sp = v0 * uni(0.25, 1.0)

        particles.append(Particle(
            x, y, dx * sp, dy * sp, choice(colors), rint(*life),
            drag=uni(0.955, 0.968), grav=uni(0.022, 0.04), trail=1,
            twk=twk, twt=0.95, sw=-1.0, base=uni(0.7, 1.0),
            refl=rint(0, 1) if rnd() < 0.2 else -1
        ))


def fw_chrysanthemum(x, y, combo):
    m, a, c = combo
    v0 = uni(4.9, 6.1)

    layer(x, y, rint(130, 165), v0, [m, m, m, a], [a, a, m],
          depth=0.3, life=(90, 130), twk=0.10)
    layer(x, y, rint(38, 55), v0 * 0.55, [a, c], [m],
          depth=0.5, life=(70, 100), twk=0.12)
    layer(x, y, rint(12, 18), v0 * 0.28, [c], [a], depth=0.8,
          life=(24, 40), drag=(0.93, 0.95), grav=(0.0, 0.01), glow=1,
          big=0.0, w=2, sw=0.5, twk=0.0)
    sparkle(x, y, rint(35, 55), v0 * 0.9, [WHITE, SILVER, a])


def fw_willow(x, y, combo):
    m, a, c = combo
    v0 = uni(3.9, 4.9)

    layer(x, y, rint(95, 125), v0, [m], [a], depth=0.55, life=(150, 205),
          drag=(0.972, 0.982), grav=(0.03, 0.048), trail=2, glow=0,
          big=0.04, twk=0.2, twt=0.5, sw=0.5, shed=0.018, refl=0.35,
          spread=(0.7, 1.0))
    layer(x, y, rint(16, 24), v0 * 0.8, [c], [m], depth=0.6, life=(35, 60),
          drag=(0.95, 0.96), grav=(0.01, 0.02), glow=1, big=0.0, w=2,
          twk=0.0)
    sparkle(x, y, rint(25, 40), v0 * 0.9, [WHITE, a], life=(60, 120))


def fw_peony(x, y, cols):
    v0 = uni(4.4, 5.4)
    cols2 = cols[1:] + cols[:1]

    layer(x, y, rint(140, 175), v0, cols, cols2, depth=0.85,
          life=(75, 110), drag=(0.955, 0.965), grav=(0.012, 0.025),
          big=0.18, twk=0.08)
    layer(x, y, rint(28, 40), v0 * 0.45, [WHITE, SILVER], [cols[0]],
          depth=0.8, life=(40, 65), twk=0.2)
    sparkle(x, y, rint(30, 45), v0 * 0.9, [WHITE, cols[0]])


def fw_glitter(x, y, combo):
    m, a, c = combo
    v0 = uni(3.4, 4.8)

    layer(x, y, rint(150, 190), v0, [m, m, a, c], [a], depth=0.9,
          life=(95, 150), drag=(0.968, 0.976), grav=(0.028, 0.04),
          glow=-1, big=0.0, twk=0.38, twt=0.95, sw=0.5, refl=0.25,
          spread=(0.35, 1.0))
    layer(x, y, rint(30, 45), v0 * 0.8, [c, WHITE], [m], depth=0.9,
          life=(60, 100), glow=0, big=0.1, twk=0.3, twt=0.9)


def fw_silver(x, y, combo):
    m, a, c = combo
    v0 = uni(4.5, 5.6)

    layer(x, y, rint(120, 150), v0, [m, m, WHITE, a], [a, ICE], depth=0.75,
          life=(100, 140), drag=(0.962, 0.97), grav=(0.02, 0.034),
          big=0.15, twk=0.45, twt=0.9)
    layer(x, y, rint(22, 30), v0 * 0.9, [WHITE, SILVER], [ICE], depth=0.5,
          life=(110, 160), drag=(0.972, 0.98), grav=(0.03, 0.045), trail=2,
          glow=-1, twk=0.3, twt=0.6, shed=0.02)
    sparkle(x, y, rint(35, 50), v0 * 0.9, [WHITE, SILVER, ICE])


def fw_multilayer(x, y, cols):
    v0 = uni(5.6, 6.4)
    c1, c2, c3 = cols

    layer(x, y, rint(80, 100), v0, [c1], [c2], depth=0.2,
          life=(95, 130), twk=0.08)
    layer(x, y, rint(55, 70), v0 * 0.66, [c2], [c3], depth=0.3,
          life=(80, 110), twk=0.1)
    layer(x, y, rint(30, 40), v0 * 0.38, [c3], [WHITE], depth=0.4,
          life=(65, 90), twk=0.12)
    layer(x, y, rint(12, 18), v0 * 0.15, [WHITE], [c3], depth=0.8,
          life=(24, 40), drag=(0.93, 0.95), grav=(0.0, 0.01), glow=1,
          big=0.0, w=2, sw=0.5, twk=0.0)
    sparkle(x, y, rint(30, 45), v0 * 0.9, [WHITE, SILVER, c1])


KINDS = [
    ("chrysanthemum", 20),
    ("willow", 24),
    ("willow_color", 8),
    ("peony", 15),
    ("glitter", 10),
    ("silver", 8),
    ("multilayer", 15),
]

_last = {"kind": None, "combo": None}


def _pick_kind():
    kinds = [k for k in KINDS if k[0] != _last["kind"]]
    total = sum(w for _, w in kinds)
    r = uni(0, total)

    for name, w in kinds:
        r -= w
        if r <= 0:
            return name

    return kinds[-1][0]


def _pick_combo(names):
    names = [n for n in names if n != _last["combo"]] or list(names)
    name = random.choice(names)
    _last["combo"] = name
    return COMBOS[name]


def create_firework(x, y, kind=None):
    """Create one explosion.  kind=None picks a varied one automatically."""

    if kind is None:
        kind = _pick_kind()

    _last["kind"] = kind

    life = 44
    power = 0.9

    if kind == "chrysanthemum":
        combo = _pick_combo(["gold", "blue", "redgold", "violet", "emerald",
                             "orange", "magenta", "ice", "rose"])
        fw_chrysanthemum(x, y, combo)
        fcol = combo[0]

    elif kind == "willow":
        combo = COMBOS["gold"]          # the signature golden willow
        _last["combo"] = "gold"
        fw_willow(x, y, combo)
        fcol, life, power = GOLD, 80, 0.7

    elif kind == "willow_color":
        combo = _pick_combo(["emerald", "silver", "rose", "ice", "orange"])
        fw_willow(x, y, combo)
        fcol, life, power = combo[0], 80, 0.7

    elif kind == "peony":
        cols = random.sample(MULTI_COLORS, rint(2, 3))
        fw_peony(x, y, cols)
        fcol = cols[0]

    elif kind == "glitter":
        combo = _pick_combo(["gold", "silver", "orange", "ice"])
        fw_glitter(x, y, combo)
        fcol = combo[0]

    elif kind == "silver":
        combo = COMBOS["silver"]
        _last["combo"] = "silver"
        fw_silver(x, y, combo)
        fcol = SILVER

    else:                               # multilayer
        cols = random.sample(MULTI_COLORS, 3)
        fw_multilayer(x, y, cols)
        fcol = cols[0]

    flashes.append(Flash(x, y, fcol, life, power))


# ---------------- ROCKET ----------------

class Rocket:

    def __init__(self):

        self.x = float(random.randint(200, 800))
        self.y = float(HEIGHT)

        self.target_y = random.randint(150, 330)

        # speed chosen so the rocket (which decelerates 1 % per frame)
        # arrives at its target height after ~1 - 1.5 seconds
        n = random.randint(62, 86)
        dist = self.y - self.target_y
        self.speed = dist * 0.01 / (1.0 - 0.99 ** n)

        self.drift = random.uniform(-0.25, 0.25)

        self.exploded = False

    def update(self):

        if self.exploded:
            return

        self.y -= self.speed
        self.speed *= 0.99
        self.x += self.drift

        if self.y < KILL_Y:

            # golden spark tail
            for _ in range(2):
                particles.append(Particle(
                    self.x + uni(-1, 1), self.y + 4,
                    uni(-0.35, 0.35), uni(0.2, 1.1),
                    random.choice((GOLD, AMBER, WHITE)), rint(14, 28),
                    drag=0.95, grav=0.02, trail=1, twk=0.25, twt=1.0,
                    sw=-1.0
                ))

            glow(self.x, self.y, GOLD, 1)
            screen.fill(WHITE, (int(self.x) - 1, int(self.y) - 1, 2, 2))

        if self.y <= self.target_y:

            create_firework(self.x, self.y)

            self.exploded = True


# ---------------- RIVER (animated) ----------------

def _wobble_blit(dst, src, t, amp, k, speed, phase):
    """Blit src onto dst in thin horizontal strips, each shifted sideways by
    a slow sine wave -> gentle, calm water distortion."""

    blit = dst.blit

    for i in range(NBANDS):
        y = i * BAND
        a = amp * (0.6 + 0.012 * y)
        dx = int(round(a * (math.sin(y * k + t * speed + phase)
                            + 0.5 * math.sin(y * k * 2.1 - t * speed * 1.7))))
        blit(src, (dx, y), (0, y, WIDTH, BAND), ADD)


def draw_water_fx():

    t = frame
    wf = water_fx
    wf.fill((0, 0, 0))

    # slow drifting glints (lower rows drift a little faster = perspective)
    blit = wf.blit

    for i in range(NBANDS):
        y = i * BAND
        off = int(t * (0.10 + 0.0045 * y)) % WIDTH
        blit(glint_wide, (0, y), (off, y, WIDTH, BAND), ADD)

    # skyline + bridge + tower reflections
    _wobble_blit(wf, static_refl, t, 1.0, 0.42, 0.033, 0.0)

    # live firework sparks mirrored in the water
    _wobble_blit(wf, refl_buf, t, 1.2, 0.37, 0.045, 1.7)

    # broad coloured shimmer under each fresh burst
    for f in flashes:

        k = f.life / f.max_life
        flicker = 0.86 + 0.14 * math.sin(t * 0.21 + f.phase)
        a = int(255 * 0.34 * f.power * (k ** 1.2) * flicker)

        if a > 2:
            ly = (HORIZON - f.y) * REFL_K
            spr = tinted("ellipse", ELLIPSE_BASE, f.color)
            spr.set_alpha(a)
            wf.blit(spr, (int(f.x) - ELL_W // 2, int(ly) - ELL_H // 2))

    screen.blit(wf, (0, HORIZON), special_flags=ADD)


# ---------------- MAIN ANIMATION ----------------

next_launch = 25


def step():
    """Advance and draw one frame (everything except events and flip)."""

    global frame, next_launch

    frame += 1

    # Night sky
    screen.fill(BLACK)

    # Background stars
    draw_stars()

    # Soft light from the bursts on the sky
    draw_sky_flashes()

    # Launch fireworks automatically
    if frame >= next_launch:

        rockets.append(Rocket())

        if rnd() < 0.2:
            next_launch = frame + rint(10, 22)     # occasional quick pair
        else:
            next_launch = frame + rint(58, 98)

    # Fade trails
    buf_short.fill(SHORT_FADE, special_flags=SUB)
    buf_long.fill(LONG_FADE, special_flags=SUB)
    refl_buf.fill(REFL_FADE, special_flags=SUB)

    # Update rockets
    for rocket in rockets:
        rocket.update()

    rockets[:] = [r for r in rockets if not r.exploded]

    # Update particles
    update_particles()

    # Composite the trails (behind the skyline, so added before it)
    screen.blit(buf_long, (0, 0), special_flags=ADD)
    screen.blit(buf_short, (0, 0), special_flags=ADD)

    age_flashes()

    # City skyline + bridge + river base
    screen.blit(foreground, (0, FG_TOP), (0, FG_TOP, WIDTH, HEIGHT - FG_TOP))

    # Calm river with reflections
    draw_water_fx()


def main():

    running = True

    while running:

        clock.tick(FPS)

        # Events
        for event in pygame.event.get():

            if event.type == pygame.QUIT:
                running = False

            if event.type == pygame.KEYDOWN:

                if event.key == pygame.K_ESCAPE:
                    running = False

                if event.key == pygame.K_SPACE:
                    create_firework(
                        random.randint(250, 750),
                        random.randint(180, 320)
                    )

        step()

        # Display
        pygame.display.flip()

    pygame.quit()


if __name__ == "__main__":
    main()
