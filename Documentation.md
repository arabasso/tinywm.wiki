# Documentation

## Defines

### Main
```c
#define TWM_IMPLEMENTATION
#define TWM_WIN32
#define TWM_X11
#define TWM_COCOA
#define TWM_GL
#define TWM_VULKAN
```

### Position and Size

```c
#define TWM_CENTER INT_MIN + 0
#define TWM_CURRENT INT_MIN + 1
#define TWM_STRETCH INT_MIN + 2
```

## Types

### twm_window

#### Win32

```c
typedef HWND twm_window;
```

#### Xlib

```c
typedef Window twm_window;
```

#### Cocoa

```c
typedef NS::Window * twm_window;
```

### Structs and Enums

```c
typedef struct twm_rect {
	int x, y;
	int width, height;
} twm_rect;

typedef struct twm_screen_mode {
	int width, height;
	int bpp;
	int hz;
} twm_screen_mode;

typedef struct twm_screen {
	int x, y, width, height;
	char name[128];
	struct {
		int count;
		int current;
		twm_screen_mode* mode;
	} modes;
} twm_screen;

typedef enum twm_window_flags {
	TWM_WINDOW_DIALOG = 0,
	TWM_WINDOW_RESIZABLE = 1 << 0,
	TWM_WINDOW_BORDERLESS = 1 << 1,
	TWM_WINDOW_FULLSCREEN = 1 << 2,
	TWM_WINDOW_DEFAULT = (TWM_WINDOW_DIALOG | TWM_WINDOW_RESIZABLE),
} twm_window_flags;

typedef enum twm_key
{
	TWM_KEY_UNKNOWN,

	TWM_KEY_A, TWM_KEY_B, TWM_KEY_C, TWM_KEY_D,
	TWM_KEY_E, TWM_KEY_F, TWM_KEY_G, TWM_KEY_H,
	TWM_KEY_I, TWM_KEY_J, TWM_KEY_K, TWM_KEY_L,
	TWM_KEY_M, TWM_KEY_N, TWM_KEY_O, TWM_KEY_P,
	TWM_KEY_Q, TWM_KEY_R, TWM_KEY_S, TWM_KEY_T,
	TWM_KEY_U, TWM_KEY_V, TWM_KEY_W, TWM_KEY_X,
	TWM_KEY_Y, TWM_KEY_Z,

	TWM_KEY_0, TWM_KEY_1, TWM_KEY_2, TWM_KEY_3,
	TWM_KEY_4, TWM_KEY_5, TWM_KEY_6, TWM_KEY_7,
	TWM_KEY_8, TWM_KEY_9,

	TWM_KEY_ESCAPE,
	TWM_KEY_TAB,
	TWM_KEY_CAPSLOCK,
	TWM_KEY_SHIFT,
	TWM_KEY_LSHIFT,
	TWM_KEY_RSHIFT,
	TWM_KEY_CONTROL,
	TWM_KEY_LCONTROL,
	TWM_KEY_RCONTROL,
	TWM_KEY_MENU,
	TWM_KEY_LALT,
	TWM_KEY_RALT,
	TWM_KEY_SPACE,
	TWM_KEY_ENTER,
	TWM_KEY_BACKSPACE,
	TWM_KEY_INSERT,
	TWM_KEY_DELETE,
	TWM_KEY_HOME,
	TWM_KEY_END,
	TWM_KEY_PAGEUP,
	TWM_KEY_PAGEDOWN,
	TWM_KEY_PRINTSCREEN,
	TWM_KEY_SCROLLLOCK,
	TWM_KEY_PAUSE,

	TWM_KEY_LEFT,
	TWM_KEY_RIGHT,
	TWM_KEY_UP,
	TWM_KEY_DOWN,

	TWM_KEY_F1, TWM_KEY_F2, TWM_KEY_F3, TWM_KEY_F4,
	TWM_KEY_F5, TWM_KEY_F6, TWM_KEY_F7, TWM_KEY_F8,
	TWM_KEY_F9, TWM_KEY_F10, TWM_KEY_F11, TWM_KEY_F12,

	TWM_KEY_NUMLOCK,
	TWM_KEY_NUMPAD0,
	TWM_KEY_NUMPAD1,
	TWM_KEY_NUMPAD2,
	TWM_KEY_NUMPAD3,
	TWM_KEY_NUMPAD4,
	TWM_KEY_NUMPAD5,
	TWM_KEY_NUMPAD6,
	TWM_KEY_NUMPAD7,
	TWM_KEY_NUMPAD8,
	TWM_KEY_NUMPAD9,
	TWM_KEY_NUMPAD_ADD,
	TWM_KEY_NUMPAD_SUBTRACT,
	TWM_KEY_NUMPAD_MULTIPLY,
	TWM_KEY_NUMPAD_DIVIDE,
	TWM_KEY_NUMPAD_DECIMAL,
	TWM_KEY_NUMPAD_ENTER,

	TWM_KEY_LSUPER,
	TWM_KEY_RSUPER,
	TWM_KEY_BROWSER_BACK,
	TWM_KEY_BROWSER_FORWARD,
	TWM_KEY_VOLUME_MUTE,
	TWM_KEY_VOLUME_DOWN,
	TWM_KEY_VOLUME_UP,

	TWM_KEY_SEMICOLON,
	TWM_KEY_EQUAL,
	TWM_KEY_COMMA,
	TWM_KEY_MINUS,
	TWM_KEY_PERIOD,
	TWM_KEY_SLASH,
	TWM_KEY_GRAVE,
	TWM_KEY_LEFT_BRACKET,
	TWM_KEY_BACKSLASH,
	TWM_KEY_RIGHT_BRACKET,
	TWM_KEY_APOSTROPHE

} twm_key;

typedef enum twm_keymod
{
	TWM_KEYMOD_NONE = 0,
	TWM_KEYMOD_SHIFT = 1 << 0,
	TWM_KEYMOD_CTRL = 1 << 1,
	TWM_KEYMOD_ALT = 1 << 2,
	TWM_KEYMOD_LSHIFT = 1 << 3,
	TWM_KEYMOD_RSHIFT = 1 << 4,
	TWM_KEYMOD_LCTRL = 1 << 5,
	TWM_KEYMOD_RCTRL = 1 << 6,
	TWM_KEYMOD_LALT = 1 << 7,
	TWM_KEYMOD_RALT = 1 << 8,
	TWM_KEYMOD_LWIN = 1 << 9,
	TWM_KEYMOD_RWIN = 1 << 10,
	TWM_KEYMOD_MENU = 1 << 11,
	TWM_KEYMOD_NUMLOCK = 1 << 12,
	TWM_KEYMOD_SCROLLLOCK = 1 << 13,
	TWM_KEYMOD_CAPSLOCK = 1 << 14,

} twm_keymod;

typedef enum twm_event_type {
	TWM_EVENT_NONE,

	TWM_EVENT_WINDOW_CLOSE,
	TWM_EVENT_WINDOW_SIZE,
	TWM_EVENT_WINDOW_MOVE,
	TWM_EVENT_WINDOW_MAXIMIZE,
	TWM_EVENT_WINDOW_MINIMIZE,
	TWM_EVENT_WINDOW_RESTORE,
	TWM_EVENT_WINDOW_ACTIVE,
	TWM_EVENT_WINDOW_INACTIVE,

	TWM_EVENT_KEY_DOWN,
	TWM_EVENT_KEY_UP,
	TWM_EVENT_KEY_CHAR,

	TWM_EVENT_RAWMOUSE_MOVE,
	TWM_EVENT_MOUSE_MOVE,
	TWM_EVENT_MOUSE_ENTER,
	TWM_EVENT_MOUSE_LEAVE,
	TWM_EVENT_MOUSE_WHEEL,
	TWM_EVENT_MOUSE_DOWN,
	TWM_EVENT_MOUSE_UP,

} twm_event_type;

typedef struct twm_window_event {
	twm_event_type type;
	twm_window window;
	int x;
	int y;
	int width;
	int height;

} twm_window_event;

typedef struct twm_keyboard_event {
	twm_event_type type;
	twm_window window;
	unsigned short key;
	char chr[5];
	twm_keymod modifiers;
} twm_keyboard_event;

typedef enum twm_mouse_button {
	TWM_MB_LEFT,
	TWM_MB_MIDDLE,
	TWM_MB_RIGHT,
	TWM_MB_X1,
	TWM_MB_X2,
} twm_mouse_button;

typedef struct twm_rawmouse_event {
	twm_event_type type;
	twm_window window;
	int dx;
	int dy;
} twm_rawmouse_event;

typedef struct twm_mouse_event {
	twm_event_type type;
	twm_window window;
	twm_mouse_button button;
	int x;
	int y;
	int z;
	int w;
} twm_mouse_event;

typedef union twm_event {
	twm_event_type type;
	twm_window_event window;
	twm_mouse_event mouse;
	twm_rawmouse_event rawmouse;
	twm_keyboard_event keyboard;
} twm_event;
```

## Function List

```c
int twm_init();

void twm_finalize();
```

### Window

```c
twm_window twm_create_window(const char* title, int x, int y, int width, int height, twm_window_flags flags);

void twm_destroy_window(twm_window window);

void twm_show_window(twm_window window, bool visible);

bool twm_window_is_visible(twm_window window);

void twm_move_window(twm_window window, int x, int y, int width, int height);

int twm_window_width(twm_window window);

int twm_window_height(twm_window window);

void twm_window_size(twm_window window, int* width, int* height);

int twm_window_x(twm_window window);

int twm_window_y(twm_window window);

void twm_window_position(twm_window window, int* x, int* y);

void twm_window_rect(twm_window window, twm_rect* rect);

void twm_title_window(twm_window window, const char* title);

void twm_window_borderless(twm_window window, bool enable);

bool twm_window_is_borderless(twm_window window);

void twm_window_fullscreen(twm_window window, bool enable);

bool twm_window_is_fullscreen(twm_window window);

void twm_set_window_ptr(twm_window window, void * ptr);

void * twm_get_window_ptr(twm_window window);

void twm_set_window_property(twm_window window, const char* name, int size, const void* value);

bool twm_get_window_property(twm_window window, const char* name, int size, void* value);

void twm_free_window_property(twm_window window, const char* name);

bool twm_window_was_closed(twm_window window);

bool twm_window_was_resized(twm_window window, int* width, int* height);
```

### Cursor

```c
void twm_cursor_position(int * x, int * y);

void twm_move_cursor(int x, int y);

void twm_clip_cursor(twm_window window);

void twm_unclip_cursor();

void twm_show_cursor(bool show);

bool twm_cursor_is_visible();

void twm_grab_cursor(twm_window window);

void twm_ungrab_cursor();
```

### Event

```c
void twm_wait_event(twm_event* evt);

int twm_peek_event(twm_event* evt);

void twm_pool_events();

int twm_mouse_x();

int twm_mouse_y();

int twm_mouse_dx();

int twm_mouse_dy();

bool twm_mb_state(twm_mouse_button button);

bool twm_key_state(twm_key key);

bool twm_keymod_state(twm_keymod key);

unsigned int twm_utf8_to_codepoint(const char* utf8, int* out_advance);
```

## Time control

```c
double twm_fps_limit(int fps, double start_time);

double twm_time();

void twm_sleep(int milliseconds);
```

### Screen

```c
int twm_screen_default();

int twm_screen_from_cursor();

int twm_screen_from_window(twm_window window);

int twm_screen_from_position(int x, int y);

int twm_screen_count();

const twm_screen * twm_screen_info(int screen_index);

int twm_current_screen_mode(int screen_index);

int twm_screen_mode_count(int screen_index);

const twm_screen_mode* twm_screen_mode_info(int screen_index, int mode_index);

int twm_select_screen_mode(int screen_index, int width, int height, int bpp, int hz);

int twm_screen_width(int index);

int twm_screen_height(int index);

void twm_screen_size(int index, int* width, int* height);

int twm_screen_x(int index);

int twm_screen_y(int index);

void twm_screen_position(int index, int* x, int* y);

void twm_screen_rect(int index, twm_rect* rect);

bool twm_change_screen_mode(int screen_index, int mode_index);
```

## OpenGL

```c
void twm_gl_set_pixel_attribs(int pixel_attribs[]);

twm_gl_context twm_gl_create_context(twm_window window, int* attribs);

void twm_gl_delete_context(twm_gl_context context);

void twm_gl_make_current(twm_gl_context context);

void twm_gl_swap_buffers(twm_gl_context context);
```

## Vulkan

```c
const char** twm_vk_get_instance_extensions(int* extension_count);

VkResult twm_vk_create_surface(twm_window window, VkInstance instance, const VkAllocationCallbacks* pAllocator, VkSurfaceKHR* pSurface);
```

## ImGui

```c
void ImGui_ImplTinyWM_Event(const twm_event* ev);

void ImGui_ImplTinyWM_NewFrame(int width, int height, double frame_time);
```