<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Juris VSCode Snippets</h1>
<p><strong>The ultimate VSCode snippet collection for Juris Framework development</strong></p>
<p>Boost your productivity with 200+ intelligent code snippets for building Juris Object VDOM applications. Get complete components, forms, layouts, and patterns with proper JSDoc type annotations.</p>
<p><img src="https://img.shields.io/badge/Juris-0.8.0-blue.svg" alt="Juris Framework">
<img src="https://img.shields.io/badge/VSCode-Snippets-green.svg" alt="VSCode">
<img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"></p>
<h2>✨ Features</h2>
<ul>
<li>🎯 <strong>200+ Snippets</strong> - Complete coverage of Juris patterns</li>
<li>📝 <strong>JSDoc Integration</strong> - Full type safety with IntelliSense</li>
<li>🏗️ <strong>Component Templates</strong> - Basic, lifecycle, headless, and typed components</li>
<li>🎨 <strong>Layout Elements</strong> - All HTML elements with class/ID variants</li>
<li>📋 <strong>Form Components</strong> - Complete login/register forms with validation</li>
<li>🔄 <strong>Interactive Patterns</strong> - Tabs, conditional rendering, array mapping</li>
<li>🏷️ <strong>Auto-closing Labels</strong> - Never lose track of nested structures</li>
<li>📱 <strong>Multi-line Formatting</strong> - Readable, maintainable code structure</li>
</ul>
<h2>🛠️ Installation</h2>
<h3>Option 1: Manual Installation (Recommended)</h3>
<ol>
<li>
<p><strong>Open VSCode User Snippets:</strong></p>
<ul>
<li>Press <code>Ctrl+Shift+P</code> (Windows/Linux) or <code>Cmd+Shift+P</code> (Mac)</li>
<li>Type "Preferences: Configure Snippets"</li>
<li>Select "javascript.json"</li>
</ul>
</li>
<li>
<p><strong>Copy the snippet configuration:</strong></p>
<ul>
<li>Visit: <a href="https://github.com/jurisjs/juris/tree/main/vscode/javascript.json">https://github.com/jurisjs/juris/tree/main/vscode/javascript.json</a></li>
<li>Copy the entire JSON content</li>
<li>Paste it into your <code>javascript.json</code> file</li>
</ul>
</li>
</ol>
<h3>Option 2: Direct File Access</h3>
<p>Navigate to your VSCode snippets folder and edit directly:</p>
<p><strong>Windows:</strong></p>
<pre><code>%APPDATA%\Code\User\snippets\javascript.json
</code></pre>
<p><strong>macOS:</strong></p>
<pre><code>~/Library/Application Support/Code/User/snippets/javascript.json
</code></pre>
<p><strong>Linux:</strong></p>
<pre><code>~/.config/Code/User\snippets\javascript.json
</code></pre>
<h3>Option 3: Workspace-Specific Installation</h3>
<ol>
<li>Create <code>.vscode/snippets/</code> folder in your project root</li>
<li>Create <code>javascript.json</code> in the snippets folder</li>
<li>Copy the snippet configuration from the GitHub repository</li>
</ol>
<h2>📖 Quick Start</h2>
<p>After installation, start typing any snippet prefix and press <code>Tab</code>:</p>
<pre><code class="language-javascript">// Type: jcomp + Tab
/**
 * @param {Object} props
 * @param {JurisContext} context
 * @returns {JurisVDOMElement}
 */
const ComponentName = (props, context) =&gt; {
    const { getState, setState } = context;
    
    return {
        div: {
            className: 'container',
            children: [
                // Your content here
            ]
        }//div.container
    };
};
</code></pre>
<h2>🎯 Snippet Categories</h2>
<h3>🏗️ Component Templates</h3>

Prefix | Description
-- | --
jcomp | Basic component with JSDoc
jcomplife | Component with lifecycle hooks
jheadless | Headless component
jcomptyped | Strongly typed component
jcompstate | Component with typed state


<h2>🎨 Class &amp; ID Shortcuts</h2>
<p>Use the <strong>dot notation</strong> for className and <strong>hash notation</strong> for ID:</p>
<pre><code class="language-javascript">// Type: jdiv.container + Tab
{div: {
    className: 'container',
    children: []
}}//div.container

// Type: jbtn#submit + Tab  
{button: {
    id: 'submit',
    text: 'Submit',
    onClick: () =&gt; handleSubmit()
}}//button#submit
</code></pre>
<h2>💡 Real-World Examples</h2>
<h3>Authentication System</h3>
<pre><code class="language-javascript">// Type: jlogin + Tab - Complete login form
// Type: jregister + Tab - Complete registration form  
// Type: jauth + Tab - Auth container with tab switching
</code></pre>
<h3>Tab Component</h3>
<pre><code class="language-javascript">// Type: jtab + Tab
export const SimpleTab = (props, { getState, setState }) =&gt; {
    return {
        div: {
            children: [
                // Tab buttons with state management
                // Dynamic content switching
            ]
        }//div
    };
};
</code></pre>
<h3>Form with Validation</h3>
<pre><code class="language-javascript">// Type: jform.contact + Tab
{form: {
    className: 'contact',
    onSubmit: (e) =&gt; {
        e.preventDefault();
        handleSubmit();
    },
    children: [
        // Form fields here
    ]
}}//form.contact
</code></pre>
<h2>🎯 Best Practices</h2>
<h3>1. Use JSDoc Types</h3>
<p>All component snippets include proper JSDoc annotations:</p>
<pre><code class="language-javascript">/**
 * @param {Object} props
 * @param {JurisContext} context
 * @returns {JurisVDOMElement}
 */
</code></pre>
<h3>2. Leverage Class/ID Shortcuts</h3>
<ul>
<li>Use <code>jdiv.container</code> for quick className assignment</li>
<li>Use <code>jbtn#submit</code> for quick ID assignment</li>
<li>Combine with multi-line formatting for readability</li>
</ul>
<h3>3. Follow Closing Label Convention</h3>
<p>All snippets include proper closing labels:</p>
<pre><code class="language-javascript">{div: {
    className: 'container',
    children: []
}}//div.container
</code></pre>
<h3>4. State Management Patterns</h3>
<pre><code class="language-javascript">// Use reactive properties for dynamic content
text: () =&gt; getState('message'),
className: () =&gt; getState('isActive') ? 'active' : 'inactive',
children: () =&gt; getState('items', []).map(item =&gt; /* ... */)
</code></pre>
<h2>🔧 Configuration</h2>
<h3>VSCode Settings</h3>
<p>Add to your VSCode settings for optimal experience:</p>
<pre><code class="language-json">{
  "editor.tabCompletion": "on",
  "editor.suggest.snippetsPreventQuickSuggestions": false,
  "editor.suggest.showSnippets": "top"
}
</code></pre>
<h3>File Associations</h3>
<p>For enhanced IntelliSense with <code>.component.js</code> files:</p>
<pre><code class="language-json">{
  "files.associations": {
    "*.component.js": "javascript"
  }
}
</code></pre>
<h2>🌟 Advanced Usage</h2>
<h3>Custom Snippet Creation</h3>
<p>Extend the snippet collection by adding your own patterns to the JSON file.</p>
<h3>Team Sharing</h3>
<p>Share the <code>.vscode/snippets/javascript.json</code> file in your project repository for team-wide consistency.</p>
<h2>🤝 Contributing</h2>
<p>Found a bug or have a suggestion?</p>
<ol>
<li>Visit the <a href="https://github.com/jurisjs/juris">Juris GitHub repository</a></li>
<li>Check the <a href="https://github.com/jurisjs/juris/tree/main/vscode/javascript.json">snippet configuration</a></li>
<li>Submit an issue or pull request</li>
</ol>
<h2>📚 Resources</h2>
<ul>
<li>📖 <a href="https://jurisjs.com/">Juris Framework Documentation</a></li>
<li>🔧 <a href="https://github.com/jurisjs/juris">Juris GitHub Repository</a></li>
<li>🎮 <a href="https://jurisjs.com/tests/juris_pure_test_interface.html">Online Testing Environment</a></li>
<li>🖊️ <a href="https://codepen.io/jurisauthor">CodePen Examples</a></li>
<li>📦 <a href="https://www.npmjs.com/package/juris">NPM Package</a></li>
</ul>
<h2>📄 License</h2>
<p>MIT License - see the <a href="https://github.com/jurisjs/juris">Juris repository</a> for details.</p>
<hr>
<p><strong>Made with ❤️ for the Juris Framework community</strong></p>
<p><em>Boost your productivity and build amazing Juris applications faster than ever!</em></p></body></html><!--EndFragment-->
</body>
</html># 🚀 Juris VSCode Snippets

**The ultimate VSCode snippet collection for Juris Framework development**

Boost your productivity with 200+ intelligent code snippets for building Juris Object VDOM applications. Get complete components, forms, layouts, and patterns with proper JSDoc type annotations.

![Juris Framework](https://img.shields.io/badge/Juris-0.8.0-blue.svg)
![VSCode](https://img.shields.io/badge/VSCode-Snippets-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## ✨ Features

- 🎯 **200+ Snippets** - Complete coverage of Juris patterns
- 📝 **JSDoc Integration** - Full type safety with IntelliSense
- 🏗️ **Component Templates** - Basic, lifecycle, headless, and typed components
- 🎨 **Layout Elements** - All HTML elements with class/ID variants
- 📋 **Form Components** - Complete login/register forms with validation
- 🔄 **Interactive Patterns** - Tabs, conditional rendering, array mapping
- 🏷️ **Auto-closing Labels** - Never lose track of nested structures
- 📱 **Multi-line Formatting** - Readable, maintainable code structure

## 🛠️ Installation

### Option 1: Manual Installation (Recommended)

1. **Open VSCode User Snippets:**
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
   - Type "Preferences: Configure User Snippets"
   - Select "javascript.json"

2. **Copy the snippet configuration:**
   - Visit: [https://github.com/jurisjs/juris/tree/main/vscode/javascript.json](https://github.com/jurisjs/juris/tree/main/vscode/javascript.json)
   - Copy the entire JSON content
   - Paste it into your `javascript.json` file

### Option 2: Direct File Access

Navigate to your VSCode snippets folder and edit directly:

**Windows:**
```
%APPDATA%\Code\User\snippets\javascript.json
```

**macOS:**
```
~/Library/Application Support/Code/User/snippets/javascript.json
```

**Linux:**
```
~/.config/Code/User\snippets\javascript.json
```

### Option 3: Workspace-Specific Installation

1. Create `.vscode/snippets/` folder in your project root
2. Create `javascript.json` in the snippets folder
3. Copy the snippet configuration from the GitHub repository

## 📖 Quick Start

After installation, start typing any snippet prefix and press `Tab`:

```javascript
// Type: jcomp + Tab
/**
 * @param {Object} props
 * @param {JurisContext} context
 * @returns {JurisVDOMElement}
 */
const ComponentName = (props, context) => {
    const { getState, setState } = context;
    
    return {
        div: {
            className: 'container',
            children: [
                // Your content here
            ]
        }//div.container
    };
};
```

## 🎯 Snippet Categories

### 🏗️ Component Templates

| Prefix | Description |
|--------|-------------|
| `jcomp` | Basic component with JSDoc |
| `jcomplife` | Component with lifecycle hooks |
| `jheadless` | Headless component |
| `jcomptyped` | Strongly typed component |
| `jcompstate` | Component with typed state |

### 🎨 Layout Elements

| Prefix | Description |
|--------|-------------|
| `jdiv` / `jdiv.` / `jdiv#` | Div container |
| `jsection` / `jsection.` / `jsection#` | Section element |
| `jheader` / `jheader.` / `jheader#` | Header element |
| `jfooter` / `jfooter.` / `jfooter#` | Footer element |
| `jnav` / `jnav.` / `jnav#` | Navigation element |
| `jmain` / `jmain.` / `jmain#` | Main content element |
| `jarticle` / `jarticle.` / `jarticle#` | Article element |
| `jaside` / `jaside.` / `jaside#` | Aside/sidebar element |

### 📋 Form Elements

| Prefix | Description |
|--------|-------------|
| `jform` / `jform.` / `jform#` | Form with submit handler |
| `jinput` / `jinput.` / `jinput#` | Input with reactive value |
| `jselect` / `jselect.` / `jselect#` | Select dropdown |
| `jbtn` / `jbtn.` / `jbtn#` | Button elements |
| `jtextarea` | Textarea with reactive value |
| `jlabel` | Label element |

### 🔐 Authentication Forms

| Prefix | Description |
|--------|-------------|
| `jlogin` | Complete login form |
| `jregister` | Complete registration form |
| `jauth` | Auth container with tabs |

### 📝 Text & Media Elements

| Prefix | Description |
|--------|-------------|
| `jp` / `jp.` / `jp#` | Paragraph element |
| `jspan` / `jspan.` / `jspan#` | Span element |
| `jh1` / `jh1.` / `jh1#` | Heading elements (h1-h6) |
| `jimg` | Image element |
| `jlink` | Anchor/link element |
| `jtext` | Reactive text element |

### 📊 Lists & Tables

| Prefix | Description |
|--------|-------------|
| `jul` / `jul.` / `jul#` | Unordered list |
| `jol` | Ordered list |
| `jli` | List item |
| `jtable` / `jtable.` / `jtable#` | Complete table |
| `jtr` | Table row |

### 🎛️ Interactive Components

| Prefix | Description |
|--------|-------------|
| `jtab` | Simple tab component |
| `jtabs` | Dynamic tab system |
| `jbtns3` | Quick 3-button array |
| `jdetails` | Details/summary element |
| `jdialog` | Dialog modal |
| `jprogress` | Progress bar |
| `jmeter` | Meter element |

### 🔄 Dynamic Patterns

| Prefix | Description |
|--------|-------------|
| `jif` | Conditional rendering |
| `jmap` | Array mapping |
| `jsub` | State subscription |
| `jstate` | New local state |
| `jservice` | Service injection |

### 🎨 Enhancement Patterns

| Prefix | Description |
|--------|-------------|
| `jenhan` | Basic DOM enhancement |
| `jenhansel` | Enhancement with selectors |
| `jenhanfn` | Enhancement with function |

### 📋 Template Compilation

| Prefix | Description |
|--------|-------------|
| `jtemplate` | Template compilation structure |

## 🎨 Class & ID Shortcuts

Use the **dot notation** for className and **hash notation** for ID:

```javascript
// Type: jdiv.container + Tab
{div: {
    className: 'container',
    children: []
}}//div.container

// Type: jbtn#submit + Tab  
{button: {
    id: 'submit',
    text: 'Submit',
    onClick: () => handleSubmit()
}}//button#submit
```

## 💡 Real-World Examples

### Authentication System

```javascript
// Type: jlogin + Tab - Complete login form
// Type: jregister + Tab - Complete registration form  
// Type: jauth + Tab - Auth container with tab switching
```

### Tab Component

```javascript
// Type: jtab + Tab
export const SimpleTab = (props, { getState, setState }) => {
    return {
        div: {
            children: [
                // Tab buttons with state management
                // Dynamic content switching
            ]
        }//div
    };
};
```

### Form with Validation

```javascript
// Type: jform.contact + Tab
{form: {
    className: 'contact',
    onSubmit: (e) => {
        e.preventDefault();
        handleSubmit();
    },
    children: [
        // Form fields here
    ]
}}//form.contact
```

## 🎯 Best Practices

### 1. Use JSDoc Types

All component snippets include proper JSDoc annotations:

```javascript
/**
 * @param {Object} props
 * @param {JurisContext} context
 * @returns {JurisVDOMElement}
 */
```

### 2. Leverage Class/ID Shortcuts

- Use `jdiv.container` for quick className assignment
- Use `jbtn#submit` for quick ID assignment
- Combine with multi-line formatting for readability

### 3. Follow Closing Label Convention

All snippets include proper closing labels:

```javascript
{div: {
    className: 'container',
    children: []
}}//div.container
```

### 4. State Management Patterns

```javascript
// Use reactive properties for dynamic content
text: () => getState('message'),
className: () => getState('isActive') ? 'active' : 'inactive',
children: () => getState('items', []).map(item => /* ... */)
```

## 🔧 Configuration

### VSCode Settings

Add to your VSCode settings for optimal experience:

```json
{
  "editor.tabCompletion": "on",
  "editor.suggest.snippetsPreventQuickSuggestions": false,
  "editor.suggest.showSnippets": "top"
}
```

### File Associations

For enhanced IntelliSense with `.component.js` files:

```json
{
  "files.associations": {
    "*.component.js": "javascript"
  }
}
```

## 🌟 Advanced Usage

### Custom Snippet Creation

Extend the snippet collection by adding your own patterns to the JSON file.

### Team Sharing

Share the `.vscode/snippets/javascript.json` file in your project repository for team-wide consistency.

## 🤝 Contributing

Found a bug or have a suggestion? 

1. Visit the [[Juris GitHub repository](https://github.com/jurisjs/juris)](https://github.com/jurisjs/juris)
2. Check the [[snippet configuration](https://github.com/jurisjs/juris/tree/main/vscode/javascript.json)](https://github.com/jurisjs/juris/tree/main/vscode/javascript.json)
3. Submit an issue or pull request

## 📚 Resources

- 📖 [[Juris Framework Documentation](https://jurisjs.com/)](https://jurisjs.com/)
- 🔧 [[Juris GitHub Repository](https://github.com/jurisjs/juris)](https://github.com/jurisjs/juris)
- 🎮 [[Online Testing Environment](https://jurisjs.com/tests/juris_pure_test_interface.html)](https://jurisjs.com/tests/juris_pure_test_interface.html)
- 🖊️ [[CodePen Examples](https://codepen.io/jurisauthor)](https://codepen.io/jurisauthor)
- 📦 [[NPM Package](https://www.npmjs.com/package/juris)](https://www.npmjs.com/package/juris)

## 📄 License

MIT License - see the [[Juris repository](https://github.com/jurisjs/juris)](https://github.com/jurisjs/juris) for details.

---

**Made with ❤️ for the Juris Framework community**

*Boost your productivity and build amazing Juris applications faster than ever!*