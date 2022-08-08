# Basics

### 1. Creating a resource<br>
In order to create your own resource, simply execute the "generate_resource" script inside the [automation] folder. The generate resource script will ask you to fill in some information, and after that it will create your resource based on the boilerplate provided by the framework.

### 2. Controllers<br>
The Armoury Framework works on a 'controller' logic. After creating a resource by using the resource generating script (detailed above), your resource will contain two controllers: one for the Server and one for the Client.
* Write any server-specific code inside the Server controller (`<your-resource>/src/server/controllers/server.controller.ts`), and any client-specific code inside the Client controller (`<your-resource>/src/client/controllers/client.controller.ts`)

### 3. Compilation
The FiveM server can only interpret *.js files, so all your *.ts files need to be compiled to *.js before testing your changes. The Armoury Framework compiles its *.ts files by making use of **webpack**. In order to compile your code, use **either** of the following options:<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;1. (VSCode tasks method): Open your resource folder and open up 'Run build tasks' window (default: `CTRL + SHIFT + B`). Press 'Compile current resource'.<br>&nbsp;&nbsp;&nbsp;<sub>_NOTE: You might need to update Powershell due to a bug related to square brackets inside folder names._<br></sub><br>
&nbsp;&nbsp;&nbsp;&nbsp;2. (Manual method): Open your resource folder with any terminal and run `npm run build`.<br><br>
<sub>After either of the methods have been executed, a compilation process should start which should finish shortly.</sub>


***

# Development
### 1. Startup code
You would most probably need to do stuff as soon as the resource has been initialized. In order to do this, simply add a constructor inside your server/client controller:

```
@FiveMController()
export class Server extends ServerController {
    constructor() {
        super();
        
        this.doSomeStuff();
    }

    private doSomeStuff(): void {
        // Your code here
    }
}
```

### 2. Event Listeners
The Armoury Framework makes writing Event Listeners much simpler and much more organized. You can either use a default event listed inside `[utils]/decorators/decorators.defaults.ts` or specify your own custom event inside the EventListener decorator, as specified below.

**The default EventListeners are:**<br>
&nbsp;&nbsp;&nbsp;1. onPlayerAuthenticate<br>
&nbsp;&nbsp;&nbsp;2. onPlayerDeath<br>
&nbsp;&nbsp;&nbsp;3. onPlayerDisconnect<br>
&nbsp;&nbsp;&nbsp;4. onResourceStop<br>
&nbsp;&nbsp;&nbsp;5. onContextMenuItemPressed<br>
&nbsp;&nbsp;&nbsp;6. onPlayerEnterVehicle<br>
&nbsp;&nbsp;&nbsp;7. onPlayerExitVehicle<br>
&nbsp;&nbsp;&nbsp;7. onPlayerClientsidedCacheLoaded<br>

**Usage examples:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;1. Using a default EventListener

```
@FiveMController()
export class Server extends ServerController {
    @EventListener()
    public onPlayerAuthenticate(playerId: number, player: Player): void {
        console.log(`Player ${player.name} has just authenticated with id ${playerId}!`);
    }
}
```

&nbsp;&nbsp;&nbsp;&nbsp;2. Using a custom EventListener (communication from Server to Client or from Client to Server)

```
@FiveMController()
export class Client extends ClientController {
    @EventListener({ eventName: `${GetCurrentResourceName()}:say-hello` })
    public onSaidHello(): void {
        console.log('Server says hello!');
    }
}

@FiveMController()
export class Server extends ServerController {
    constructor() {
        super();

        this.sayHelloToPlayer(0);
    }

    public sayHelloToPlayer(playerId: number): void {
        TriggerClientEvent(`${GetCurrentResourceName()}:say-hello`, playerId);
    }
}
```

&nbsp;&nbsp;&nbsp;&nbsp;3. Using a custom EventListener (communication from Client to Client)

```
// first resource
@FiveMController()
export class Client extends ClientController {
    constructor() {
        super();

        emit('say-hello');
    }
}

// second resource
@FiveMController()
export class Client extends ClientController {
    @EventListener({ eventName: 'say-hello', direction: EVENT_DIRECTIONS.CLIENT_TO_CLIENT })
    public onSaidHello(): void {
        console.log('I said Hello to myself from another resource..!');
    }
}
```

### 3. Exports
Mark a function to be available for use from other resources as well.

```
// first resource
@FiveMController()
export class Server extends ServerController {
    @Export()
    public sayHello(): void {
       console.log('I have been used!');
    }
}

// second resource
@FiveMController()
export class Server extends ServerController {
    constructor() {
        super();

        global.exports['first-resource'].sayHello();
    }
}
```

### 4. Commands
Easily add a command by using the @Command() decorator. The @Command() decorator also allows restricting a command to a specific admin level.

**Usages:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;1. Command usable by any player<br>
```
@FiveMController()
export class Server extends ServerController {
    @Command()
    public sayHello(source: number, args: any[]): void {
        console.log('Hello!');

        // Command becomes usable in-game as '/sayhello'.
    }
}
```

&nbsp;&nbsp;&nbsp;&nbsp;2. Admin-restricted command<br>
```
@FiveMController()
export class Server extends ServerController {
    @Command(6) // 6 is the required admin level
    public sayHelloAsAdmin(source: number, args: any[]): void {
        console.log('Hello! I am an admin!');

        // Command becomes usable in-game as '/sayhelloasadmin'.
    }
}
```