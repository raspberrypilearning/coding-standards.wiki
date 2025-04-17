# 3.1 Settings and Setup
- Always give the project a name.
- Use the High Contrast Color Mode for improved readability.
- Always give the project a name.
![project name text entry](https://github.com/raspberrypilearning/coding-standards/blob/master/images/project-name.png)

# 3.2 Editor Terminology
- Follow provided naming conventions for consistency.
![labeled scratch editor](https://github.com/raspberrypilearning/coding-standards/blob/master/images/scratch-interface.png)

# 3.3 Naming Conventions
- **Sprites and Backdrops:** Use descriptive names reflecting their role or appearance. Rename defaults like "sprite1" to "hero" or "player".
- **Case:** Use lower case for all names. Separate words with spaces rather than underscores or capital letters.
- **Variables and Lists:** Choose clear and descriptive names, such as "score" or "enemy list".

  ![changing variable 'cat score' by 1](https://github.com/raspberrypilearning/coding-standards/blob/master/images/change_variable.png)

# 3.4 Organisation of Code
- **Scripts Arrangement:** Organise scripts logically, grouping related blocks together to enhance readability and debugging.
- **Use of Comments:** Utilise Scratch's built-in comments on blocks when necessary, particularly in starter projects or instructions, to provide additional clarity.

  ![scratch block with menu to add comment](https://github.com/raspberrypilearning/coding-standards/blob/master/images/add-comment.png)

  ![scratch block with comment attached](https://github.com/raspberrypilearning/coding-standards/blob/master/images/move_comment.png)

# 3.5. Event Handling
- **Single Event Listener:** Prefer using one ![when green flag clicked](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFD966&textColor=%23000000&fontFamily=roboto&width=161&height=14&text=when%20green%20flag%20clicked) block per sprite to initiate actions. Manage multiple behaviours within this script using control blocks.
- **Broadcasting Messages:** Utilise broadcasts to communicate clearly between sprites. Name broadcasts meaningfully.

# 3.6 Control Structures
- **Loops:** Use ![repeat](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFBE4C&textColor=%23000000&fontFamily=roboto&width=42&height=14&text=repeat) or ![forever](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFBE4C&textColor=%23000000&fontFamily=roboto&width=49&height=14&text=forever) loops appropriately. Ensure loops have clear exit conditions to prevent infinite loops unintentionally.
- **Conditional Statements:** Use ![if](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFBE4C&textColor=%23000000&fontFamily=roboto&width=14&height=14&text=if) and ![if-else](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFBE4C&textColor=%23000000&fontFamily=roboto&width=49&height=14&text=if-else) blocks for clear and simple decision-making logic.

# 3.7 Motion and Positioning
- **Coordinate System:** Be mindful of Scratch’s coordinate system, where ![0, 0](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=28&height=14&text=0%2C%200) is the centre. Clearly position sprites using ![x](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=7&height=14&text=x) and ![y](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=7&height=14&text=y) coordinates.
- **Initialisation:** Always initialise ![x, y](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=28&height=14&text=x%2C%20y) positions and ![direction](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=direction) using code blocks, rather than by using the user interface.
  ![scratch block to set a sprite's position](https://github.com/raspberrypilearning/coding-standards/blob/master/images/set_xy.png)
  ![scratch block to set a sprite's x position](https://github.com/raspberrypilearning/coding-standards/blob/master/images/set_x.png)
  ![scratch block to set a sprite's y position](https://github.com/raspberrypilearning/coding-standards/blob/master/images/set_y.png)
  ![scratch block to set a sprite's direction](https://github.com/raspberrypilearning/coding-standards/blob/master/images/set_direction.png)

- **Rotation Style:** Set rotation styles appropriately using code blocks (![don't rotate](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=84&height=14&text=don`t%20rotate),![left-right](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=70&height=14&text=left-right), or ![all around](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=70&height=14&text=all%20around)) for expected behaviour during motion.

  ![scratch block to set a sprite's rotation style](https://github.com/raspberrypilearning/coding-standards/blob/master/images/set_rotation.png)

# 3.8 Looks and Sounds
- **Costume Naming:** Clearly name costumes based on their purpose or action, like "walking 1" or "jumping pose".
- **Sound Management:** Name sounds based on function (e.g., "jump sound", "background music"). Keep audio clips concise to maintain performance.
- **Initialisation:** Always initialise ![size](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23CCB3FF&textColor=%23000000&fontFamily=roboto&width=28&height=14&text=size) using code blocks, rather than by using the user interface.

  ![scratch block to set a sprite's size](https://github.com/raspberrypilearning/coding-standards/blob/master/images/set_size.png)

# 3.9 Variables and Lists
- **Scope:** Determine appropriate scope (sprite-specific or global) based on usage context. Use **global** scope as default unless sprite-specific is absolutely required.
- **Initialisation:** Always initialise variables at the beginning of scripts to ensure they have defined initial values.

  ![scratch block setting score variable to 0](https://github.com/raspberrypilearning/coding-standards/blob/master/images/set_score.png)

# 3.10 My Blocks
- **Purpose:** Use My Blocks only for repetitive code or complex functionalities, promoting modularity. Avoid their use unnecessarily.
- **Naming:** Name My Blocks descriptively, clearly indicating their function, such as "move to start position" or "check collision".

# 3.11 Instructional style
- **Highlighting** Highlight text that refers to a block using the colour associated with that block. (e.g) `![go to x:100 y:50](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=112&height=14&text=go%20to%20x%3A100%20y%3A50), ![delete this clone](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFBE4C&textColor=%23000000&fontFamily=roboto&width=119&height=14&text=delete%20this%20clone)
- **Sprite identity** Include an image of the sprite that the script is attached to.

  ![player one sprite](https://github.com/raspberrypilearning/coding-standards/blob/master/images/player_one.png)

  ![A short program to move a sprite and display a message](https://github.com/raspberrypilearning/coding-standards/blob/master/images/instructional_style.png)





- **Scratchblocks** Use [Scratchblocks](https://scratchblocks.github.io/#?style=scratch3&script=) to create PNG code blocks for online use or SVG code blocks for printed use. Save the code used for easy maintenance of the instructions. (Scratchblocks can be saved as a [URL](https://scratchblocks.github.io/#?style=scratch3&script=when%20flag%20clicked%0Ago%20to%20x%3A(0)%20y%3A(0)%0Aturn%20cw%20(15)%20degrees%0Asay%20%5Bhello%5D%0A))

```html
https://scratchblocks.github.io/#?style=scratch3&script=when%20flag%20clicked%0Ago%20to%20x%3A(0)%20y%3A(0)%0Aturn%20cw%20(15)%20degrees%0Asay%20%5Bhello%5D%0A
```

- Scratch palette for text highlighting

| Block type | Colour |
| ---------- | ------ |
| motion | ![#80B5FF](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2380B5FF&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%2380B5FF) |
| looks | ![#CCB3FF](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23CCB3FF&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%23CCB3FF) |
| sound | ![#E19DE1](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23E19DE1&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%23E19DE1) |
| events | ![#FFD966](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFD966&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%23FFD966) |
| control | ![#FFBE4C](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFBE4C&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%23FFBE4C) |
| sensing | ![#85C4E0](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%2385C4E0&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%2385C4E0) |
| operators | ![#7ECE7E](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%237ECE7E&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%237ECE7E) |
| variables | ![#FFA54C](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FFA54C&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%23FFA54C) | 
| myblocks | ![#FF99AA](https://images.placeholders.dev/?dy=5&fontSize=14&fontWeight=400&bgColor=%23FF99AA&textColor=%23000000&fontFamily=roboto&width=63&height=14&text=%23FF99AA) |