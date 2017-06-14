# Welcome to the HelloWorld Wiki
## The basic code for gaming
This as a code shows only the window where the game is to played along with captions!

import pygame <br>

pygame.init() <br>
display_width = 800  <br>
display_height = 600  <br>
black = (0,0,0)  <br>
gameDisplay = pygame.display.set_mode((display_width, display_height))  <br>
pygame.display.set_caption('Game')  <br>
clock = pygame.time.Clock() <br>

def game_loop(): <br>
	gameExit = False <br>
	while not gameExit: <br>
		for event in pygame.event.get(): <br>
			if event.type == pygame.QUIT: <br>
				pygame.quit() <br>
				quit() <br>
		pygame.display.update() <br>
		clock.tick(120) <br>

game_loop() <br>
pygame.quit() <br>
quit() <br>

### Just provide with the appropriate indentations!