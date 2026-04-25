# Revo-i-pivo1
from kivy.app import App
from kivy.uix.widget import Widget
from kivy.graphics import Color, Rectangle
from kivy.core.text import Label as CoreLabel
from kivy.clock import Clock
from kivy.core.window import Window
from kivy.utils import get_color_from_hex
import math

class AnimatedHeart(Widget):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.angle = 0
        self.speed = 0.4          # повільний рух
        self.num_steps = 60
        self.text_index = 0
        self.texts = ["люблю пиво", "люблю рево", "люблю пиво", "люблю рево"]

        self.label = CoreLabel(text=self.texts[0], font_size=28, bold=True)
        self.label.refresh()
        self.texture = self.label.texture
        self.texture_size = list(self.texture.size)

        self.heart_color = (1, 0.2, 0.5, 1)

        self.rects = []
        with self.canvas:
            Color(*self.heart_color)
            for _ in range(self.num_steps):
                rect = Rectangle(texture=self.texture, size=self.texture_size)
                self.rects.append(rect)

        Clock.schedule_interval(self.update, 1/60)
        Window.bind(on_touch_down=self.on_touch)

    def update(self, dt):
        self.angle += self.speed      # повільніше
        center_x = self.center_x
        center_y = self.center_y
        scale = min(self.width, self.height) / 25

        for i, rect in enumerate(self.rects):
            t = i * (2*math.pi/self.num_steps) + math.radians(self.angle)
            x = 16 * math.sin(t)**3
            y = 13*math.cos(t) - 5*math.cos(2*t) - 2*math.cos(3*t) - math.cos(4*t)
            pos_x = x * scale + center_x - rect.size[0]/2
            pos_y = y * scale + center_y - rect.size[1]/2
            rect.pos = (pos_x, pos_y)

    def on_touch(self, *args):
        self.text_index = (self.text_index + 1) % len(self.texts)
        self.label = CoreLabel(text=self.texts[self.text_index], font_size=28, bold=True)
        self.label.refresh()
        self.texture = self.label.texture
        self.texture_size = list(self.texture.size)
        for rect in self.rects:
            rect.texture = self.texture
            rect.size = self.texture_size

class HeartApp(App):
    def build(self):
        Window.clearcolor = get_color_from_hex('#1a1a2e')
        return AnimatedHeart()

if __name__ == '__main__':
    HeartApp().run()
