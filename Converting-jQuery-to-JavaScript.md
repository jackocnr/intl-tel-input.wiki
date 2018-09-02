### Selectors

- $("body") => document.body
- $("html") => document.documentElement
- $(selector) => document.querySelector(selector)
- $elem.find(selector) => elem.querySelector(selector)
- $elem.parent() => elem.parentNode
- $elem.closest('.country') => elem.closest('.country')

### Event Listeners

- $elem.on(eventName, handler) => elem.addEventListener(eventName, handler)
  - Note: 3rd arg of `false` (for `useCapture`) not needed as not supporting IE8 - see [addEventListener docs](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#Browser_compatibility)
- $elem.off(eventName) => elem.removeEventListener(eventName, handler) // note you must keep a ref to handler for this
- Key event listeners: use `e.key === "+"` instead of `e.which === 43`
  - See [key docs](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key)

__To defer event handling to some ancestor__

    $ancestorElem.on(eventName, elemSelector, handler)

=>

    var handler = function(e) {
        var elem = e.target.closest(elemSelector);
        if (elem) {
          // do stuff
        }
    }
    ancestorElem.addEventListener(eventName, handler, false)

### Class manipulation

- $elem.addClass(c) => elem.classList.add(c)
- $elem.removeClass(c) => elem.classList.remove(c)
- $elem.toggleClass(c) => elem.classList.toggle(c)
- $elem.hasClass(c) => elem.classList.contains(c)
- $elem.attr('class') = 'some classes' => elem.className = 'some classes'

### Utils

- $.inArray(item, arr) > -1 => arr.indexOf(item) > -1 // note: could use arr.includes(item) but would require polyfill for IE11
- $.extend({}, defaults, options) => Object.assign(defaults, options)
- $.trim(s) => s.trim()
- $input.val() => input.value

### Creating/appending elements

    $("<div>", {"class": c}).appendTo(parent);

=>

    var elem = document.createElement("div");
    elem.className = c;
    container.appendChild(elem);

__To add copy:__

    $elem.text(s)

=>

    var elemText = document.createTextNode(text);
    elem.appendChild(elemText)

__To append a HTML string:__

- $elem.append(htmlString) => elem.insertAdjacentHTML('beforeend', htmlString);

### Attributes

- $elem.attr("placeholder") => elem.getAttribute("placeholder")
- $elem.attr("placeholder", p) => elem.setAttribute("placeholder", p)