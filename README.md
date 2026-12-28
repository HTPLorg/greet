# greet

Friendly greetings for HTPL programs.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install greet
htpl pm install greet@0.1.1
```

## Usage

```html
<import src="gadgets/greet/gadget.htpl" />
```

## API

- `hello(name: string) -> string` - Returns 'Hello, {name}!'
- `goodbye(name: string) -> string` - Returns 'Goodbye, {name}!'
- `welcome(name: string, place: string) -> string` - Returns 'Welcome to {place}, {name}!'

## License

MITNC-1.0. See [LICENSE](LICENSE).
