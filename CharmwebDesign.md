# Charmweb Design, Installation, and Execution

The current version of `charmweb` shares the common `chemu` C code in the `chemu/src` directory. Lauren’s initial implementation of `charmweb` copied the `chemu` C code to a unique repository:

```
https://github.com/lk-umw-cpsc/charmweb
```

The initial `charmweb` modified two of the underlying C modules. The function `void` `reset_pipeline` was added to `cpu.c/cpu.h`, and the function `struct` `memorydump` `dump_raw` was added to `memory.c/memory.h`. These modifications are incorporated into the common C code base in the `chemu/src` directory. 

## charmweb

Charm is a system that consists of the Charm ISA, Charm Assembly Language, Charm Assembler (`chasm`), Charm C Compiler (`chibicc`), Charm Linker (`chlink`), and the Charm Emulator (`chemu`). `chemu` consists of a collection of C files that emulate a computer that executes Charm “binary” code created from Charm assembly by `chasm`. `chemu` is an executable program that runs on a Linux computer. The original Linux version of `chemu` provides two interfaces to the emulator - terminal and `ncurses`. `charmweb` creates a browser interface to a Flask web server that communicates with  the C code of the emulator. `charmweb` consists of several components as shown in Figure 1.

[[images/charmwebdesigndrawing.jpg|charmweb design drawing]]

## charmweb Flask Webserver

The `charmweb` Flask web server interfaces with Chemu using two modules (or files): the `chemuw.py` and `chemupython.c`. The `chemupython.c` file is used to create a Python module, `chemu`, which `chemuw.py` imports. This import allows `chemuw.py` to call the C functions in `chemupython.c`, which calls functions in `command.c`. See Figure 1.

### chemuw.py

`chemuw.py` is the “entry point” for the Flask server. The server’s routes are defined using `app.route`, which associates a URL with a function and specifies whether the function receives `GET` and `POST` requests. The format for using `app.route` is shown as follows.

```
@app.route('/', methods=['GET', 'POST'])
def home():
```

This example associates the function `home` with the `/` URL. It states that the function `home` accepts both `GET` and `POST` requests. The `methods=['GET', 'POST']` is an optional parameter for `app.route`. If the `methods` parameter is omitted, the function only receives `GET` requests.

`GET` requests encode their arguments in their URL, while `POST` requests “hide” this information in the HTTP header. The actual placement of the data accompanying a `POST` request is not important when writing Flask code because the app.route function can examine the `POST` data rather easily. Consider the `filepicker` HTML file, which is associated with the / URL. The `filepicker` HTML has the following line.

```
<input type="radio" name="os-choice" id="pick-os" value="user" onclick="onChooseOSSelected()">
```

The JavaScript file `filepick.js` defines the function `onChooseOSSelected`. When this function assigns the variable `chooseOSFilePicker.disabled` = `false`, the  \
`os` = `request.form['os-choice']` contains the filename of the OS selected. The `app.route` function `pick_files` associated with the `/init` URL can access this information via the following.

```
@app.route('/init', methods=['GET', 'POST'])
def pick_files():
    if request.method == 'GET':
        return render_template('filepicker.html')
    elif request.method == "POST":
        os = request.form['os-choice']
        print(os)
```

The Python code in the function defined beneath the `@app.route` definition contains logic to process the `GET` and `POST` information that is passed from the browser. This Python logic eventually makes a call to C code that is in the `chemupython.c` module. This C code is available to be called because `chemuw.py` imports `chemu`, which is created from `chemupython.c`.

### chemupython.c

The code in `chemupython.c` consists of two components - interface functions from the original `chemu.c` and Python C modules. The `chemupython`.c file is used to create a Python module that can be imported into `.py` files. The first half of `chemupython.c` contains global variables and several interface functions from the original `chemu.c` file. These interface functions call functions in the various `.c` files from Chemu. The functions in the bottom half of `chemupython.c` are exposed to Python’s module system, which then allows `chemuw.py` to call these C functions. These C functions use structs, data types, and functions defined in `Python.h` (a header file that comes with Python) in order to supply the Flask server with information about the emulator’s state. Most importantly, the bottom half C code calls the upper half Chemu interface functions to communicate with the emulator. The bottom half C code keeps track of which portions of the emulator’s state changed after the last command was executed. That information is then sent to the user’s web browser, first by encapsulating the information in Python objects, and then as JSON which is sent to the user’s browser.

The `chemupython.c` file has two static structures that connect the C and Python. `chemuMethods` is an array of methods in `chemupython.c` that `chemuw.py` calls. `chemuModule` defines the C code into a Python module. You will notice that `chemuMethods` maps the name `init` to `method_init`, and that `chemuModule` defines the module name to be `chemu`. This allows `chemuw.py` to call the function `chemu.init`, which actually calls the function `method_init`. You can read more about extending Python with a C module at [Extending Python](https://docs.python.org/3/extending/extending.html).

```
// Null-terminated array of methods available in the module
static PyMethodDef chemuMethods[] = {
    {"init", method_init, METH_VARARGS, "Initializes Chemu"},
    {"do", method_do, METH_VARARGS, "Runs a command within Chemu"},
    {"reset", method_reset, METH_VARARGS, "Resets the emulator"},
    {NULL, NULL, 0, NULL}
};

// Module struct pointing to chemuMethods
static struct PyModuleDef chemuModule = {
    PyModuleDef_HEAD_INIT,
    "chemu",
    "Python interface for Chemu",
    -1,
    chemuMethods
};
```

### Sample Code for chemuw.py and chemupython.c

This section describes how the `charmweb` Flask web server communicates with the Chemu emulator. The user issues Chemu emulator commands to control execution of a program. For example, the user loads a program, changes values of registers, changes values of memory, sets breakpoints, steps instructions, and runs. The Chemu file `command.c` processes these commands, running the program and updating the emulator’s state. The function `do_cmd` is called to execute a command. \

```
int do_cmd(int argc, char **cmdargv) ← Function in command.c
```

Figure 2 shows the flow from `chemuw.py` to `chemupython.c` to `command.c`.

[[images/charmwebcontrolflow.jpg|charmweb control flow]]

In the charmweb browser, a user types a command such as `s` for step or `d` `0x100` to dump memory starting at address `0x100`. This user action results in a `POST` being sent to the `/` URL defined in `chemuw.py` by 

```
@app.route('/', methods=['GET', 'POST'])  ← Function in chemuw.py
def home():
```

There are many details in the function `home`, but the key function call is 

```
result = chemu.do(command) ← Function call in chemuw.py
```

The function call to `chemu.do` calls the function `method_do` in `chemupython.c`. The `chemuw.py` file has an import statement (`import chemu`). The module `chemu` is created from the `chemupython.c` file, and it has several functions that can be called, one of which is `chemu.do`. See section [chemupython.c Initialization](#chemupythonc-initialization) for details on module `chemu` and its function.

```
static PyObject *method_do(PyObject *self, PyObject *args) ← Function in chemupython.c
```

`method_do` is defined in the bottom half of `chemupython.c`. The `method_do` `args` parameter is a string that was typed by the user. The words in the `args` parameter are extracted into an array of pointers to strings (`static` `char` `*cmdargv[MAXARGS]`). Then `method_do` calls the function `do_cmd` in `command.c`.

```
do_cmd(argc, &cmdargv) ← Function in command.c
```

The function `do_cmd` executes the command, changing the state of the Chemu emulator, which is captured in global variables that are available in the `chemupython.c` file. After calling `do_cmd`, the `method_do` function places the updated state information into several PyObject pointer variables, and returns the result.

```
    PyObject *instruction_list = grab_instructions();
    PyObject *output_strings = grab_output(command);
    PyObject *flag_updates = grab_flag_updates();
    PyObject *updated_registers = grab_updated_registers();
    PyObject *returnValue = Py_BuildValue("{sOsOsOsOsOsO}", 
            "registers", updated_registers, 
            "instructions", instruction_list,
            "output", output_strings,
            "flags", flag_updates,
            "dumpupdates", dump_updates,
            "floaties", get_floaty_messages());
    return returnValue;
```

The result returned to `chemuw.py` is a Python dictionary with 6 keys that are the blue font words shown above. As shown previously, the call to `do_cmd` started in `chemuw.py` as

```
result = chemu.do(command) ← Function call in chemuw.py
```

When this function returns, `chemuw.py` accesses the updated register values  by using Python dictionary as `result['registers']`. The processing described is happening in the `charmweb` Flask webserver. The information is passed to the browser as JSON data by a call to `jsonify`.

```
return jsonify(
                register_updates=result['registers'], 
                instruction_frame=result['instructions'], 
                output=result['output'], 
                halt=halted, 
                branch=branch,
                flags=result['flags'],
                dump=dump,
                ldump=l_instructions,
                dumpUpdates = result['dumpupdates'],
                messages=result['floaties'])
```

### Creating chemu Module from chemupython.c

The `chemu` module is created from a collection of `.c` files as defined in the `setup.py` file. The `chemupython.c` file provides the interface functions that allow Python to call functions such as `chemu.do`. The other .c files are those from the Chemu emulator such as `cpu.c`, `memory.c`, `command.c`, `isa.c`, etc. All of these files are combined into the `chemu` Python module, which is imported in `chemuw.py`. See the file `setup.py` for details on creating module `chemu`. Somehow, when you execute `setup.sh` from the terminal, the contents of `setup.py` are used to actually build the `chemu` module. I assume this happens with the `pip` `install` `.` line. You never get a file called chemu to import; however, you do get a wheel file in the bin directory. Maybe the wheel is where everything is.

### setup.sh File

```
#!/bin/bash
python3 -m venv venv
source venv/bin/activate
pip3 install wheel
pip3 install flask
pip3 install .
```

### chemupython.c Initialization

The `chemuw.py` file is the entry point for the charmweb Flask webserver. `chemuw.py` imports `chemu`. See previous section for how to create the module `chemu`. 

```
import chemu
```

The import statement results in Python calling `PyInit_chemu`, which is in `chemupython.c`. The function `PyInit_chemu` returns information about the module by passing it the contents of `chemuModule`, a special `struct`. That `struct` contains a pointer to `chemuMethods`, which is a null-terminated array of `PyMethodDef` `structs`. These `structs` contain a name and description for a method that the module has, along with a function pointer to a C function that will be called when that Python method is called. `init`, `do`, and `reset` are defined as methods that can be called, and they point to `method_init`, `method_do`, and `method_reset`, respectively. After importing `chemu`, the `method_do` function (for example) can be called by `chemu.do(command)`. The rest of the C code within `chemupython.c` contains functions used by these two functions to query the emulator’s state. The functions in `chemupython.c` call `do_cmd` and a few other functions from the Chemu emulator. They also reference global variables in the Chemu emulator. Note that the reset method doesn’t appear to be working as intended at the time of writing this and may be removed.

### charmweb URLs

Upon starting the program, a Flask webserver is created, which listens for HTML requests at 127.0.0.1 (aka localhost), on port 5000. The web server contains four routes (or valid URLs): (1) `/` (2) `/ini`t (3) `/commandhistory` and (4) `/reinitialize`. 

1. `/` - is the homepage
2. `/init` - is the set up page. 
3. `/commandhistory` - isn’t an actual web page; instead, it sends some JSON to the browser that contains the user’s command history.
4. `/reinitialize` - isn’t a web page either; it resets the emulator and redirects the user’s browser to the /init page.

### charmweb Sessions

The Flask web server uses a _session_ to keep track of the user interface’s state in between page reloads. Using a session allows the user to leave the page or close the browser tab, come back, and the emulator will still be in the state they left it in. Sessions may allow us to eventually allow the Flask server to serve different users their own emulator session. The session object you see being used as a dictionary is where this state is being stored.

## charmweb Browser

The user’s browser is the interface for loading Charm programs, executing them, and observing the outputs. `charmweb` has two web pages that are displayed in the browser. Each web page has its own .html file - `filepicker.html` and `index.html`.

* **Welcome to Chemu!** page - also the filepicker page - `filepicker.html` -  this is where user’s begin. They select a binary file to load. They also optionally select an OS load. 

[[images/welcomtochemu.jpg|charmweb intro page]]

Figure 3. Welcome to Chemu! web page

* **Chemu Web Interface** page -  `index.html` - this is where users control the execution of their program by entering step commands, examining/setting values in registers, examining/setting values in memory, setting breakpoints, and running code.

[[images/charmwebinterface.jpg|Charmweb Interface]]

Figure 4. Chemu Web Interface web page

### Browser connecting to Local Host (filepicker.html)

After running `charmweb` via the `./run.sh` command in a Linux terminal, the user enters a local host IP Address ([http://127.0.0.1:5000](http://127.0.0.1:5000)) into their browser, which connects to the Flask server. The browser sends a `GET` request, which is processed by the `pick_files` function in `chemuw.py` connected to the `/init` route. `pick_files` replies to the `GET` request by serving the  `filepicker.html` template, which is shown in Figure 3. The user uses this HTML form to pick their `.o` file and optional OS file. When submitted, the form sends a `POST` request to the `/init` route. The `POST` request contains the `.o` filename and the optional OS filename. `pick_files` processes the POST request as follows.

* The picked file is saved in the `uploads` folder within the project’s root. 
* Assuming the user gave valid form input, `chemu.init()` is called. chemu.init is located in the chemupython.c file as the method_init function. , initializing the emulator. 
* The user is redirected to the / route, causing Flask to serve up the `index.html` template, which is shown in Figure 4.

`filepick.js` contains the JavaScript code associated with `filepicker.html`.

### Chemu Web Interface Use (index.html)

The `index.html` template (shown in Figure 4) is a lot more complicated than the `filepicker.html` template. `index.html` includes Jinja code that injects the template with HTML elements that are populated with information about the emulator’s user interface state (instructions, register values, etc). The file `main.js` contains the JavaScript code associated with `index.html`. A simple example is described to show the connection between `index.html` and `main.js`. 

* `index.html` has a `&lt;script>` element that includes the `main.js` file. This makes the functions in `main.js` visible to the HTML elements in `index.html`.
* `index.html` has a step button defined as \
`&lt;button type="button" id="step-button" onclick="stepPressed()">Step&lt;/button>`
* The `stepPressed` function in `main.js` is associated with the step button in `index.html.`
* When the user presses the step button in the browser, the browser calls the `stepPressed` function.
* The `stepPressed` function calls `runCommand` (also in `main.js`). 
* The `runCommand` does several things, but the primary action is to generate a `POST` request to the `/` route in the charmweb Flask webserver. The `POST` request has a JSON stringify version of the `s` command. 
* The `app.route` `/` is connected to the `home` function, located in the `chemuw.py` file. `home` processes the `POST` request. `home` calls `chemu.do` (which is actually the function `method_do` function in the `chemuPython.c` file - recall `chemuPython.c` is used to create the `chemu` module that `chemuw.py` imports). `chemu.do` calls `do_cmd`, which is located in `command.c`. `do_cmd` recognizes s as the step command and executes one instruction in the Chemu emulator. 

The user’s browser waits for an AJAX response each time a command is executed. This is accomplished within the `runCommand` function (`main.js`) by telling the browser that the `responseReceived` function is to be called when the server responds to the AJAX `POST` request. The `POST` request sent by the user’s browser to the Flask server includes a single argument as JSON: the command, sent as a key-value pair `{command:'some command'}`. The results sent back by Flask are a much larger JSON dictionary that includes everything that changed after the command executed, if anything.

The overall approach uses a mix of vanilla JavaScript and JQuery to alter the contents of the page, altering both the information on the page and the classes of given elements to show what changed. `home.css` and `filepicker.css` are the stylesheets for the homepage and init page, respectively. `themes.css` defines some CSS variables which are used for changing the theme. By default, the UMW theme is used. The class of the HTML tag on both pages is changed to ‘dark’ to activate the dark theme, which overrides the default blue styling. A cookie stores the user’s theme preference, which is checked when `activestyle.js` is loaded by either page.

`main.js` is the script file for the homepage, while `filepick.js` contains the scripts for the `/init` page. `main.js` in particular contains the code that updates the user interface and communicates with the Flask server via AJAX.

### JS Files

* `main.js` - Java script file associated with the homepage.
* `filepick.js` - Java script file associated with the /init page
* `activate.js` - Java script file associated with **???**.

### CSS Files

There are several CSS files.

* `filepicker.css` - stylesheet for the init page.
* `home.css` - stylesheet for the homepage. Note that this is a sass CSS file; use "`sass home.scss home.css`" to build `home.css` 

    I changed home.css to get two buttons - Step and Step Over

    ```
    main input, main button {
        width: 45%;
        font-family: Cousine;
        font-size: 1.2vw;
        padding: 0.3vw;
    }
    ```

* `reset.css` - 
* `themes.css` - 

## HTML, CSS, and JavaScript

This is the heart of the user interface and is by far the most complicated of the three main pieces of the project. Flask first serves the `filepicker.html` template via the `/init` route, which contains an HTML form that allows the user to pick their `.o` file and optional OS file. When submitted, the form sends a file to the Flask server, which is then saved in the uploads folder within the project’s root. After this is done (assuming the user gave valid form input), chemu.init() is called, initializing the emulator, and the user is redirected to the / route, causing Flask to serve up the `index.html` template. This template is a lot more complicated and includes Jinja code that injects the template with HTML elements that are populated with information about the emulator’s user interface state (instructions, register values, etc).

These HTML elements include divs for the “floaty windows” that appear when the user runs `d` or `l`, and three section tags for the page’s three main sections: the I/O window, the instruction window, and the register window. As mentioned earlier, vanilla JavaScript and JQuery are used to alter both the content of these elements as well as their classes. Manipulating the classes allows us to change how an element is displayed on the page, such as adding the yellow update highlight. Changing the content of an HTML tag is as simple as editing its innerHTML field.

JavaScript events are used to make the webpage react to user input, such as clicking the ‘Step’ button or entering a command. In both cases, the `runCommand` JavaScript function within `main.js` is called, creating an AJAX HTML POST request containing the aforementioned JSON object which is sent to the Flask Server. This is done by creating an XMLHttpRequest object and filling it with information about our request, such as the destination URL, content type, as well as what functions the page should call once the server responds to our request (or an error occurs because the server couldn’t be reached).

Our request bubbles down to the Flask server (`chemuw.py`), which calls `chemu.do(command)`, which calls `method_do` within `chemupython.c`. This function calls the emulator’s `do_cmd` (or `do_script`) function, executing the command. `method_do` then checks the emulator’s output arrays and its state variables, determines what changed, and bubbles that information back up to Flask as Python objects so that the user interface can be updated.

Flask then manipulates the Python objects it received from the C code to make it “prettier”/usable, stores that information in the session dictionary, then encapsulates the information into a JSON object and returns it to the user’s browser. The `responseReceived` method within `main.js` then displays all of that information to the user. ☺️

## Charmweb Installation

Chemu Web (`chemuw`) is a web frontend for the Charm emulator. It allows you to run Charm `.o` files within your web browser and see how instructions affect the emulator’s registers and memory. Establishing `charmweb` consists of two steps. Step 1 clones a GitHub repo and builds the `charmweb` server. Step 2 runs the `charmweb` server and connects your browser to it, allowing you to load programs and enter commands. 

## Building the Charmweb Server

1. The directory `charm/chemu` contains the `charmweb` code. The directory `charm/chemu/src` contains the `chemu` C code used by `charmweb`.
2. Open a terminal. If you’re running Ubuntu within Windows, open an Ubuntu window to access the terminal. The commands listed below will be entered in the terminal
3. cd into the `charm/chemu` directory.
4. If you’re running Ubuntu within Windows, run the following command:

    ```
    sudo ./dependencies.sh 
    ```

    This will take about 5 minutes to finish executing.

    This installs binaries required to run the `setup.sh` script in the next step

5. Run the `setup.sh` script using the following command 

    ```
    ./setup.sh
    ```

    This creates a virtual Python environment installs the necessary Python modules to run `chemuw`

### setup.py

`setup.py` is the file that builds the Flask server that contains the `chemu` C code. `setup.py` is the file that reaches into `chemu/src` to collect the `chemu` C code. The `depends` line in the following `setup.py` code uses relative paths to get the C code. For example, the snipped `depends=['src/bit_functions.h'` reaches from the `chemu` directory into the `chemu/src` directory. This is the place I wanted to use parallel directories - one for `charmweb` and another for `chemusrc`, but the Python build mechanism does not support this style of building with `depends=['../chemusrc/bit_functions.h'`. I think Python build supports complete path specifications, but we need relative paths for those who download to build.

from distutils.core import setup, Extension

```
def main():
    setup(name="chemu",
          version="1.0.0",
          description="Python interface for Chemu",
          author="Lauren Knight",
          author_email="lknight2@mail.umw.edu",
          ext_modules=[Extension("chemu", ['chemupython.c', 'src/cpu.c', 'src/memory.c', 'src/command.c', 'src/isa.c', 'src/bit_functions.c', 'src/dict.c'],
          depends=['src/bit_functions.h', 'src/charmopcodes.h', 'src/cpu.h', 'src/dict.h', 'src/isa.h', 'src/memory.h'])])
if __name__ == "__main__":
    main()
```

### setup.sh

Running setup.sh creates `charmweb`, which uses a Python virtual environment. Three modules are installed - wheel, flask, and `charmweb`. `charmweb` is the source code located in the same directory as setup.sh, and it is installed with the pip3 install . command. This command uses the `setup.py` file to build the `charmweb` executable.

```
#!/bin/bash
python3 -m venv venv
source venv/bin/activate
pip3 install wheel
pip3 install flask
pip3 install .
```

## Running Charmweb and Connecting Your Browser to it

Now that `charmweb` is built, you can run it and connect your server to it.

1. `./run.sh` - enter this while in the `charmweb` folder. This runs the `charmweb` server. It is a local server running on your computer in the terminal in which you entered the command.
2. In your browser, enter `http://127.0.0.1:5000` which connects your browser to the `charmweb` server started in step 1.
3. When done, go back to your terminal, enter `CTRL-C` to terminate the web server.

### run.sh

run.sh contains commands that run `charmweb` within the Flask server. The virtual environment is activated and `flask` is started with the `chemuw` `flask` app. `chemuw.py` is the Python file located in the same directory as run.sh, and is described in [chemuw.py](#chemuwpy). The third line in the code below is on one line in the `run.sh` file.

```
#!/bin/bash
source venv/bin/activate
sleep 1 && printf "Navigate to http://127.0.0.1:5000 to use the emulator!\nHit CTRL+C to stop the emulator server\n" & flask --app chemuw run > /dev/null 2>&1

