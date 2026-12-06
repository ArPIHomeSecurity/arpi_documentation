The user interface is built with modern web technologies providing a responsive, cross-platform experience:

## Technology Stack

- **Angular 22.x** - Modern TypeScript-based frontend framework
- **Angular Material** - Material Design component library  
- **Ionic Framework** - Cross-platform mobile development
- **Capacitor 8** - Native mobile app capabilities
- **RxJS** - Reactive programming for real-time updates
- **Socket.IO Client** - Real-time bidirectional communication
- **Angular i18n** - Internationalization support

## Application Modes

The application supports multiple deployment modes:

### 1. Production Mode
Full-featured application connecting to backend services on Raspberry Pi

### 2. Development Mode  
Local development with live reload and debugging tools

### 3. Demo Mode
Standalone application with mock services for demonstrations

### 4. Mobile App Mode
Native mobile application using Capacitor framework

## Source code

The source code of the backend system: [arpi_webapplication](https://github.com/ArPIHomeSecurity/arpi_webapplication).
It is a sub-module of the arpi_management project: [arpi_management](https://github.com/ArPIHomeSecurity/arpi_management.git)

You find how to get the source code [here](index.md#getting-the-code)!

## Prerequisites

Use a supported Node.js release from `package.json`; Node.js 24.15+ is recommended.
Install the locked dependency versions before development or build commands:

```bash
cd webapplication
npm ci
```

## Normal mode

In normal mode you can build the web application and you can host localized version with Nginx.

### Development

Building and running:
```bash
# building the application with locales
ng build --localize
# start serving the web application on http://localhost:4200
npm run serve-dev
```

```bash
# building the application with auto update in terminal 1
ng build --localize --watch --poll 2000

# after the application is built first starting the webserver in terminal 2
npm run serve-dev
```

### Production


Building locally:
```bash
# building the application with locales
ng build --configuration=production --localize
```

Deploying to Raspberry:
```bash
# go to the arpi_management project
pipenv run ./install.py --env install webapplication
```

Running on Raspberry:
```bash
sudo systemctl start nginx
```

## Demo mode

In the demo mode the application can be run as a standalone application without backend the service.

### Development

This mode is for running the web application in demo development mode locally with
a mock REST API.

```bash
# building the application with locales
ng build --configuration=demo-dev --localize
# start serving the web application on http://localhost:4200
npm run serve-demo-dev
```

```bash
# building the application with auto update in terminal 1
ng build --configuration=demo-dev --localize --watch --poll 2000

# after the application is built first starting the webserver in terminal 2
npm run serve-demo-dev
```

### Production

This mode is for running the web application in demo mode on GitHub pages.

```bash
# building the application with locales
ng build --configuration=demo --localize
# start serving the web application on http://localhost:4200
npm run serve-demo
```

## Translations

You can update the translations of the application with the following command.

```bash
npm run extract-i18n
```

Run the command from the `webapplication` directory. It extracts translatable
strings and merges them into the configured XLIFF catalogs in `src/locales`.
The current translation catalogs are `messages.hu.xlf` (Hungarian) and
`messages.it.xlf` (Italian); English is the source language.

1. Mark user-visible template text with Angular's `i18n` attribute. In
   TypeScript, use `$localize` for user-visible strings.
2. Run `npm run extract-i18n` to add or refresh messages in the catalogs.
3. Translate each message's `<target>` in the relevant `messages.<locale>.xlf`
   file, preserving its source text and message ID.
4. Build the production application to check the localized catalogs:

   ```bash
   ng build --configuration=production --localize
   ```

Adding another language also requires registering its locale and XLIFF catalog
in the Angular configuration before extracting and translating its messages.
