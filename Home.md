# Welcome to the HelloWorld Wiki
## The basic code for gaming
This as a code shows only the window where the game is to played along with captions!

import pygame

pygame.init()
display_width = 800
display_height = 600
black = (0,0,0)
gameDisplay = pygame.display.set_mode((display_width, display_height))
pygame.display.set_caption('Game')
clock = pygame.time.Clock()

def game_loop():
	gameExit = False
	while not gameExit:
		for event in pygame.event.get():
			if event.type == pygame.QUIT:
				pygame.quit()
				quit()
		pygame.display.update()
		clock.tick(120)

game_loop()
pygame.quit()
quit()