import pygame
import random

# Initialize Pygame
pygame.init()

# Constants
WIDTH, HEIGHT = 600, 600
CELL_SIZE = 20
GRID_WIDTH = WIDTH // CELL_SIZE
GRID_HEIGHT = HEIGHT // CELL_SIZE
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
RED = (255, 0, 0)
YELLOW = (255, 255, 0)

# Classes
class Pacman:
    def __init__(self):
        self.x = GRID_WIDTH // 2
        self.y = GRID_HEIGHT // 2
        self.direction = 'RIGHT'
    
    def move(self):
        if self.direction == 'RIGHT':
            self.x += 1
        elif self.direction == 'LEFT':
            self.x -= 1
        elif self.direction == 'UP':
            self.y -= 1
        elif self.direction == 'DOWN':
            self.y += 1

class Pellet:
    def __init__(self, x, y):
        self.x = x
        self.y = y

class Ghost:
    def __init__(self, x, y):
        self.x = x
        self.y = y

# Functions
def draw_grid(surface):
    for y in range(0, HEIGHT, CELL_SIZE):
        pygame.draw.line(surface, WHITE, (0, y), (WIDTH, y))
    for x in range(0, WIDTH, CELL_SIZE):
        pygame.draw.line(surface, WHITE, (x, 0), (x, HEIGHT))

def draw_pacman(surface, pacman):
    pygame.draw.circle(surface, YELLOW, (pacman.x * CELL_SIZE + CELL_SIZE // 2, pacman.y * CELL_SIZE + CELL_SIZE // 2), CELL_SIZE // 2)

def draw_pellets(surface, pellets):
    for pellet in pellets:
        pygame.draw.circle(surface, WHITE, (pellet.x * CELL_SIZE + CELL_SIZE // 2, pellet.y * CELL_SIZE + CELL_SIZE // 2), 2)

def draw_ghosts(surface, ghosts):
    for ghost in ghosts:
        pygame.draw.rect(surface, RED, (ghost.x * CELL_SIZE, ghost.y * CELL_SIZE, CELL_SIZE, CELL_SIZE))

def main():
    screen = pygame.display.set_mode((WIDTH, HEIGHT))
    pygame.display.set_caption('Pacman')
    clock = pygame.time.Clock()

    pacman = Pacman()
    pellets = [Pellet(random.randint(0, GRID_WIDTH - 1), random.randint(0, GRID_HEIGHT - 1)) for _ in range(10)]
    ghosts = [Ghost(random.randint(0, GRID_WIDTH - 1), random.randint(0, GRID_HEIGHT - 1)) for _ in range(3)]

    running = True
    while running:
        screen.fill(BLACK)
        draw_grid(screen)
        draw_pacman(screen, pacman)
        draw_pellets(screen, pellets)
        draw_ghosts(screen, ghosts)
        pygame.display.flip()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_LEFT:
                    pacman.direction = 'LEFT'
                elif event.key == pygame.K_RIGHT:
                    pacman.direction = 'RIGHT'
                elif event.key == pygame.K_UP:
                    pacman.direction = 'UP'
                elif event.key == pygame.K_DOWN:
                    pacman.direction = 'DOWN'

        pacman.move()
        clock.tick(10)  # Control the speed of the game

    pygame.quit()

if __name__ == '__main__':
    main()
