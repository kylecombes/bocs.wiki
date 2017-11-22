# General information

The BOCS has a 2.7" [PaPiRus](https://github.com/PiSupply/PaPiRus) e-ink display (like a Kindle) with a resolution of 264 x 176 pixels. Images should be saved as `PNG` or `BMP` files for best results.

# Using the display

#### Displaying an image

To display an image saved on the Raspberry Pi on the screen, simply add the following line of code:

   ```python
   self.eink.set_image("media/puzzle_name/image_name.png")
   ```

(That's assuming you've placed your image in a folder named after your puzzle in the `raspi/media` folder. Otherwise, you'll need to update the path accordingly.)

#### Displaying some text

To display some text, like "Hello, world!", just add the following line of code:

   ```python
   self.eink.set_text("Hello, world!")
   ```

(If your text contains double-quotes, you'll need to escape them like so: `"Sally said, \"What have you done?\""`)