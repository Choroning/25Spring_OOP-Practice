# Lecture 16 — Swing Components and Graphics

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16

> **Learning Objectives:**
> 1. Receive input with check boxes, radio buttons, combo boxes, lists, and sliders and handle the events of each
> 2. Organize an application's commands with menus, tool bars, dialogs, and Actions
> 3. Explain Swing's structure that separates models from views and build a table with a TableModel
> 4. Draw shapes and strings by overriding paintComponent() and explain how repaint() works
> 5. Place strings with font metrics, mix translucent colors, and draw images and accumulate a drawing in an image
> 6. Build animations and drawing programs with Swing timers and mouse input

---

## Table of Contents

- [1. Selection Components and Their Events](#1-selection-components-and-their-events)
  - [1.1 JCheckBox and Item Events](#11-jcheckbox-and-item-events)
  - [1.2 JRadioButton and ButtonGroup](#12-jradiobutton-and-buttongroup)
  - [1.3 JComboBox and JList](#13-jcombobox-and-jlist)
  - [1.4 JSlider and JProgressBar](#14-jslider-and-jprogressbar)
- [2. Menus, Tool Bars, and Dialogs](#2-menus-tool-bars-and-dialogs)
  - [2.1 Menus](#21-menus)
  - [2.2 Tool Bars and Tool Tips](#22-tool-bars-and-tool-tips)
  - [2.3 Dialogs of JOptionPane](#23-dialogs-of-joptionpane)
  - [2.4 JDialog and Modal Dialogs](#24-jdialog-and-modal-dialogs)
  - [2.5 Actions](#25-actions)
- [3. Models and Views](#3-models-and-views)
  - [3.1 Models of Swing Components](#31-models-of-swing-components)
  - [3.2 TableModel and JTable](#32-tablemodel-and-jtable)
  - [3.3 JTabbedPane, JSplitPane, and JScrollPane](#33-jtabbedpane-jsplitpane-and-jscrollpane)
  - [3.4 Borders and Look and Feel](#34-borders-and-look-and-feel)
- [4. Graphics](#4-graphics)
  - [4.1 The Coordinate System and paintComponent()](#41-the-coordinate-system-and-paintcomponent)
  - [4.2 Drawing Methods of Graphics](#42-drawing-methods-of-graphics)
  - [4.3 The Flow of Repainting](#43-the-flow-of-repainting)
  - [4.4 Animation with Swing Timers](#44-animation-with-swing-timers)
  - [4.5 Drawing with the Mouse](#45-drawing-with-the-mouse)
  - [4.6 Font Metrics and Color Transparency](#46-font-metrics-and-color-transparency)
  - [4.7 Images, Clips, and Double Buffering](#47-images-clips-and-double-buffering)
- [5. Common Mistakes](#5-common-mistakes)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Selection Components and Their Events

Among the components listed in Table 3 of Lecture 12, those that let the user choose one or more of several values can be called selection components. A selection component raises, when its selection state changes, events that follow the rules of Lecture 12, Section 5.11. The following program changes the state of each component in code, prints the events the listeners receive, and at the end lays the components out on one panel and draws them.

```java
import javax.swing.*;
import javax.swing.event.*;
import java.awt.*;
import java.awt.event.*;
import java.awt.image.BufferedImage;
import java.io.File;
import javax.imageio.ImageIO;

public class Selection {
    public static void main(String[] args) throws Exception {
        JCheckBox bold = new JCheckBox("Bold");
        bold.addItemListener(e -> System.out.println("check box: "
                + (e.getStateChange() == ItemEvent.SELECTED ? "SELECTED" : "DESELECTED")));
        bold.doClick();                                         // select
        bold.doClick();                                         // deselect

        JRadioButton small = new JRadioButton("Small"), medium = new JRadioButton("Medium", true),
                     large = new JRadioButton("Large");
        ButtonGroup sizes = new ButtonGroup();                  // group so only one is selected
        sizes.add(small); sizes.add(medium); sizes.add(large);
        large.doClick();
        System.out.println("radio: small=" + small.isSelected() + " medium=" + medium.isSelected()
                + " large=" + large.isSelected());

        JComboBox<String> fruit = new JComboBox<>(new String[] {"apple", "banana", "kiwi"});
        fruit.addItemListener(e -> System.out.println("combo item " + e.getItem() + " "
                + (e.getStateChange() == ItemEvent.SELECTED ? "SELECTED" : "DESELECTED")));
        fruit.addActionListener(e -> System.out.println("combo action, index "
                + fruit.getSelectedIndex() + " = " + fruit.getSelectedItem()));
        fruit.setSelectedIndex(2);

        JList<String> list = new JList<>(new String[] {"Java", "C", "Python", "Kotlin"});
        list.addListSelectionListener(e -> {
            if (!e.getValueIsAdjusting())                        // only when the selection settles
                System.out.println("list selection " + list.getSelectedValuesList());
        });
        list.setSelectedIndices(new int[] {0, 2});

        JSlider volume = new JSlider(0, 100, 50);
        volume.addChangeListener(e -> System.out.println("slider value " + volume.getValue()));
        volume.setValue(75);
        volume.setValue(150);                                    // beyond the maximum

        JProgressBar progress = new JProgressBar(0, 10);
        progress.setValue(7);
        progress.setStringPainted(true);
        System.out.println("progress " + progress.getPercentComplete() + " " + progress.getString());

        if (args.length > 0) render(args[0], bold, small, medium, large, fruit, list, volume, progress);
    }

    static void render(String file, JComponent... cs) throws Exception {
        JPanel p = new JPanel(new GridLayout(0, 2, 8, 8));
        p.setBorder(BorderFactory.createEmptyBorder(8, 8, 8, 8));
        JPanel radios = new JPanel(new FlowLayout(FlowLayout.LEFT, 4, 0));
        radios.add(cs[1]); radios.add(cs[2]); radios.add(cs[3]);
        p.add(cs[0]); p.add(radios); p.add(cs[4]); p.add(new JScrollPane(cs[5])); p.add(cs[6]); p.add(cs[7]);
        p.setSize(440, 190);
        layoutAll(p);
        BufferedImage img = new BufferedImage(440, 190, BufferedImage.TYPE_INT_RGB);
        Graphics2D g = img.createGraphics(); p.paint(g); g.dispose();
        ImageIO.write(img, "png", new File(file));
    }

    static void layoutAll(Container c) { c.doLayout(); for (Component k : c.getComponents()) if (k instanceof Container cc) layoutAll(cc); }
}
```

```text
check box: SELECTED
check box: DESELECTED
radio: small=false medium=false large=true
combo item apple DESELECTED
combo item kiwi SELECTED
combo action, index 2 = kiwi
list selection [Java]
list selection [Java, Python]
slider value 75
slider value 100
progress 0.7 70%
```

![Figure 1. Check box, radio buttons, combo box, list, slider, and progress bar](../../images/Lec16_Selection-Components.png)

*Figure 1. Check box, radio buttons, combo box, list, slider, and progress bar*

Figure 1 is the program above drawing the components in their final state. The check box is deselected after two clicks, Large is selected among the radio buttons, kiwi in the combo box, and Java and Python in the list. The slider is at its maximum 100, and the progress bar shows 70%.

### 1.1 JCheckBox and Item Events

`JCheckBox` is a box that toggles between selected and deselected, and several of them are independent of each other. When its state changes, an `ItemEvent` occurs and `itemStateChanged()` of the `ItemListener` is called, and `getStateChange()` of the event tells `ItemEvent.SELECTED` or `ItemEvent.DESELECTED`. The first two output lines are the result of clicking the check box twice with `doClick()`, which selected and then deselected it. The current state can be read at any time with `isSelected()` and changed with `setSelected(boolean)`. A check box also raises an `ActionEvent` when clicked, but when the state is changed in code with `setSelected()`, only the `ItemEvent` occurs, so use an `ItemListener` not to miss state changes.

### 1.2 JRadioButton and ButtonGroup

`JRadioButton` is a button for choosing exactly one of several options. A radio button on its own is selected independently, like a check box, so to allow only one to be selected the buttons must be put together in a `ButtonGroup`. When one button in the group is selected, the previously selected button is deselected automatically. The program above created Medium as initially selected and clicked Large, so Medium was deselected and only Large is selected. A `ButtonGroup` is only a logical device that ties buttons together and is not a component, so it is not attached to the screen; each radio button is `add()`ed to the screen separately. The three radio buttons in Figure 1 were put in one FlowLayout panel (Lecture 12, Section 3.6).

### 1.3 JComboBox and JList

`JComboBox<E>` is a component for choosing one item from a drop-down list, and `JList<E>` is a component that always shows its list and allows several items to be chosen together. Both are generic classes with the element type as their type parameter (Lecture 9, Section 2).

Changing the combo box selection from apple to kiwi raises three events: `DESELECTED` for the previous item apple, `SELECTED` for the new item kiwi, and an `ActionEvent` announcing that the selection changed. The selected item is read with `getSelectedItem()` and its position with `getSelectedIndex()`. Switching to `setEditable(true)` also lets the user type a value that is not in the list.

A list raises a `javax.swing.event.ListSelectionEvent` when its selection changes. While the user drags the mouse to choose several items, events occur one after another, so to act only when the selection is finished, handle only events whose `getValueIsAdjusting()` is `false`. `setSelectedIndices({0, 2})` in the program above selects positions 0 and 2 in turn, so two events occurred, and in the last event `getSelectedValuesList()` is `[Java, Python]`. The selection mode is set with `setSelectionMode()`; with `ListSelectionModel.SINGLE_SELECTION` only one item can be chosen. When there are many items, the list is put in a `JScrollPane` as in Figure 1.

### 1.4 JSlider and JProgressBar

`JSlider` lets the user choose an integer between a minimum and a maximum by dragging a knob along a bar. `new JSlider(0, 100, 50)` is a slider with range 0-100 and initial value 50. When the value changes, a `ChangeEvent` occurs and `stateChanged()` of the `ChangeListener` is called. A `ChangeEvent` does not carry what changed, so the listener reads the current value again with `getValue()`. The `slider value 100` in the output is the result of the slider clamping the out-of-range 150 to its maximum 100.

`JProgressBar` is not a component the user chooses with but one that shows how far a task has progressed. With range 0-10 and value 7, `getPercentComplete()` is 0.7, and `setStringPainted(true)` shows the text `70%` on the bar. A progress bar is used with long-running work, so the typical form is a `SwingWorker` of Lecture 12, Section 5.8 updating its value in `process()`.

---

<br>

## 2. Menus, Tool Bars, and Dialogs

### 2.1 Menus

A menu consists of three levels: the menu bar at the top of the frame (`JMenuBar`), the menus in it (`JMenu`), and the menu items that appear when a menu is opened (`JMenuItem`).

```java
JMenuBar bar = new JMenuBar();
JMenu file = new JMenu("File");
file.setMnemonic(KeyEvent.VK_F);                    // Alt+F opens the menu

JMenuItem open = new JMenuItem("Open...");
open.setAccelerator(KeyStroke.getKeyStroke(KeyEvent.VK_O, InputEvent.CTRL_DOWN_MASK));
open.addActionListener(e -> openFile());            // menu items also raise action events

file.add(open);
file.addSeparator();                                // a separator line
file.add(new JMenuItem("Exit"));
bar.add(file);
frame.setJMenuBar(bar);                             // attached to the frame, not the content pane
```

Choosing a menu item raises an `ActionEvent`, as a button does, so an `ActionListener` is registered in the same way. A **mnemonic** is a character pressed together with Alt to open a menu, and an **accelerator** is a shortcut key that runs an item directly without opening the menu (Ctrl+O above). The menu bar is attached directly to the frame with `setJMenuBar()` and sits just below the title bar regardless of the layout of the content pane. A menu can contain items with a selection state, such as `JCheckBoxMenuItem` and `JRadioButtonMenuItem`, and another `JMenu` (a submenu). This is why `JMenu` is a subclass of `JMenuItem` in the hierarchy of Lecture 12, Section 1.2.

### 2.2 Tool Bars and Tool Tips

`JToolBar` is a container that gathers buttons for frequently used commands in one row. It is usually placed in NORTH of a content pane that uses BorderLayout, and icon buttons are `add()`ed to it. The user can drag the tool bar to another edge of the window or detach it into a separate window, and `setFloatable(false)` turns this off. To let the same command run from both a menu item and a tool-bar button, register the same listener on both components.

A **tool tip** is a short description that appears when the mouse rests over a component for a moment. Any `JComponent` gets one by setting a string, as in `setToolTipText("Open a file")`, and giving tool tips to icon-only tool-bar buttons is basic usability.

### 2.3 Dialogs of JOptionPane

`JOptionPane` shows commonly used kinds of dialogs with a single static method. Besides `showMessageDialog()` and `showInputDialog()`, used in Lectures 2 and 3, there are the following methods.

| Method | What it shows | Return value |
|:-----|:-----|:-----|
| `showMessageDialog(parent, msg)` | A message and an OK button | None |
| `showConfirmDialog(parent, msg)` | A question and Yes, No, Cancel buttons | An `int` constant for the button pressed |
| `showInputDialog(parent, msg)` | A question and an input field | The `String` entered, `null` if cancelled |
| `showOptionDialog(...)` | Buttons of your choice | The position of the button pressed |

*Table 1. Main methods of JOptionPane*

The return value of a confirm dialog is one of the `int` constants `JOptionPane.YES_OPTION`, `NO_OPTION`, and `CANCEL_OPTION`, and if the user closes the window without pressing a button, `CLOSED_OPTION` is returned. So compare with the constants, as in `if (answer == JOptionPane.YES_OPTION)`, and handle the case of a closed window too. These methods do not return until the user answers, yet the screen keeps being repainted in the meantime. The toolkit ensures that other events are not blocked even while a modal dialog (Section 2.4) is showing, so these methods may be called inside event listeners, that is, on the EDT.

### 2.4 JDialog and Modal Dialogs

A dialog that `JOptionPane` cannot make (for example, a settings window with several input fields) is built by extending or creating a `JDialog` and laying out components in it. `JDialog` is a top-level window like `JFrame` and has its own content pane (Lecture 12, Section 1.2).

If the third argument of `new JDialog(owner, "Settings", true)` is `true`, it is a **modal** dialog. While a modal dialog is showing, the user cannot operate its owner window, and `setVisible(true)` does not return until the dialog is closed. So code that reads the entered values after the dialog closes can be written on the line right after `setVisible(true)`. With `false` it is a **modeless** dialog: the dialog and the owner window can be used together, and `setVisible(true)` returns at once. A window kept open for repeated use, such as a find window, is made modeless, and a window whose answer is needed before continuing, such as one asking whether to save, is made modal.

### 2.5 Actions

Section 2.2 said that to run the same command from a menu item and a tool-bar button, the same listener is registered on both components. But a command carries, besides the code to run, a name, an icon, a tool tip, shortcut keys, and an enabled state saying whether it can run now, and sharing only the listener means adjusting this state on each component separately. `javax.swing.Action` is an interface that extends `ActionListener` to hold the code to run together with this state; usually one extends `AbstractAction` and implements only `actionPerformed()` [1].

```java
Action save = new AbstractAction("Save") {                 // one command; "Save" becomes NAME
    @Override public void actionPerformed(ActionEvent e) { saveFile(); }
};
save.putValue(Action.SHORT_DESCRIPTION, "Save the current file");

JMenuItem item = new JMenuItem(save);                      // two components made from the same Action
JButton button = new JButton(save);
save.setEnabled(false);                                    // disables the menu item and the button together
```

A component built from an `Action`, as in `new JMenuItem(save)` and `new JButton(save)`, takes the `Action`'s properties as its own. `NAME`, the string passed to the constructor, becomes the text of both components, and `SHORT_DESCRIPTION` becomes the button's tool tip [1]. The components keep watching the `Action`'s property changes, so a single `setEnabled(false)` disables the menu item and the button together. Turning off the save command when there is nothing to save can be handled in the one `Action` instead of on each component.

---

<br>

## 3. Models and Views

### 3.1 Models of Swing Components

Most Swing components keep their data and state apart from their display, in **model** objects [2]. A button keeps its pressed, selected, and enabled states in a `ButtonModel`, a list keeps its items in a `ListModel` and its selection state in a `ListSelectionModel`, and a table keeps the values of its cells in a `TableModel`. The component itself takes the role of the **view**, which draws the contents of the model on the screen and passes the user's input to the model.

> **Definition:** **Model-view separation** is a design that splits the model, which holds the data and its rules, and the view, which shows the data, into different objects, and has the model notify the views with events when it changes. Several views can show one model together, and the model's code does not change when the screen changes.

```mermaid
flowchart LR
    U["User input"] --> V["View<br>JTable"]
    V -->|"setValueAt()"| M["Model<br>TableModel"]
    M -->|"announces changes with TableModelEvent"| V
    M -->|"same event"| V2["Another view<br>e.g. a chart"]
```

*Figure 2. Passing changes between a model and its views*

> **[Software Engineering]** The MVC (Model-View-Controller) pattern of software engineering separates the model, the view, and the controller that handles input. Swing uses a variant that merges the view and the controller into one UI delegate object and separates only the model. That the appearance of components can change with the look and feel (Lecture 12, Section 1.1) is also because the UI delegate does the drawing.

### 3.2 TableModel and JTable

`JTable` is a table that shows data in rows and columns. If the data is small and fixed, it can be created directly with `new JTable(Object[][] data, String[] columnNames)`, but if the data changes or cells follow rules, create a model that extends `AbstractTableModel`. The model must implement the three methods that give the number of rows, the number of columns, and the value of a cell, and it overrides the column names, editability, and value changes as needed.

```java
import javax.swing.*;
import javax.swing.table.AbstractTableModel;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.List;
import javax.imageio.ImageIO;

public class ScoreTable {
    record Row(String name, int score) { }

    static class ScoreModel extends AbstractTableModel {              // model: data and its rules
        private final String[] columns = {"Name", "Score", "Pass"};
        private final List<Row> rows = new ArrayList<>();

        void add(String name, int score) {
            rows.add(new Row(name, score));
            fireTableRowsInserted(rows.size() - 1, rows.size() - 1);   // notify the views
        }

        @Override public int getRowCount() { return rows.size(); }
        @Override public int getColumnCount() { return columns.length; }
        @Override public String getColumnName(int c) { return columns[c]; }
        @Override public Object getValueAt(int r, int c) {
            Row row = rows.get(r);
            return switch (c) {
                case 0 -> row.name();
                case 1 -> row.score();
                default -> row.score() >= 60 ? "yes" : "no";
            };
        }
        @Override public boolean isCellEditable(int r, int c) { return c == 1; }
        @Override public void setValueAt(Object v, int r, int c) {
            rows.set(r, new Row(rows.get(r).name(), Integer.parseInt(v.toString())));
            fireTableRowsUpdated(r, r);
        }
    }

    public static void main(String[] args) throws Exception {
        ScoreModel model = new ScoreModel();
        JTable table = new JTable(model);                               // view: shows the model
        model.addTableModelListener(e -> System.out.println("model changed: rows "
                + e.getFirstRow() + "-" + e.getLastRow() + ", type " + e.getType()));
        model.add("Kim", 90);
        model.add("Lee", 55);
        model.add("Park", 72);
        System.out.println("table rows " + table.getRowCount() + ", columns " + table.getColumnCount()
                + ", header " + table.getColumnName(0) + "/" + table.getColumnName(1) + "/" + table.getColumnName(2));
        System.out.println("Lee: " + table.getValueAt(1, 1) + " pass=" + table.getValueAt(1, 2)
                + ", editable name? " + table.isCellEditable(1, 0) + ", score? " + table.isCellEditable(1, 1));
        table.setValueAt("65", 1, 1);                                   // the edit goes to the model
        System.out.println("Lee after edit: " + model.getValueAt(1, 1) + " pass=" + model.getValueAt(1, 2));

        if (args.length > 0) {
            JPanel sp = new JPanel(new BorderLayout());
            sp.add(table.getTableHeader(), BorderLayout.NORTH);
            sp.add(table, BorderLayout.CENTER);
            sp.setSize(300, 70);
            layoutAll(sp);
            BufferedImage img = new BufferedImage(300, 70, BufferedImage.TYPE_INT_RGB);
            Graphics2D g = img.createGraphics(); sp.paint(g); g.dispose();
            ImageIO.write(img, "png", new File(args[0]));
        }
    }

    static void layoutAll(Container c) { c.doLayout(); for (Component k : c.getComponents()) if (k instanceof Container cc) layoutAll(cc); }
}
```

```text
model changed: rows 0-0, type 1
model changed: rows 1-1, type 1
model changed: rows 2-2, type 1
table rows 3, columns 3, header Name/Score/Pass
Lee: 55 pass=no, editable name? false, score? true
model changed: rows 1-1, type 0
Lee after edit: 65 pass=yes
```

![Figure 3. A JTable showing ScoreModel](../../images/Lec16_Table.png)

*Figure 3. A JTable showing ScoreModel*

`ScoreModel` stores students' names and scores in a list, and the third column, Pass, is not stored but computed from whether the score is 60 or more. `add()` adds a row and then notifies the model's listeners of the change with `fireTableRowsInserted()`. `JTable` registers itself as such a listener when it receives the model, so it receives this notification and draws the new row on the screen. `type 1` in the output is `TableModelEvent.INSERT`, meaning a row was inserted, and `type 0` is `UPDATE`, meaning values changed.

`isCellEditable()` returns `true` only for the score column (1), so the user can change only scores. When the user edits a cell, `JTable` calls `setValueAt()`; the program above imitates this with `table.setValueAt("65", 1, 1)`. The model changes Lee's score to 65 and announces it with `fireTableRowsUpdated()`, and the Pass column, without being changed separately, is computed as `yes` the next time `getValueAt()` is called. Figure 3 draws this state. In this way the rules of the data are kept once in the model, and the table only shows the values the model gives.

### 3.3 JTabbedPane, JSplitPane, and JScrollPane

These three containers decide how other components share the screen.

- `JTabbedPane` keeps one panel per tab and shows only that panel when its tab is clicked. Tabs are added with `tabs.addTab("General", generalPanel)`; it is like the CardLayout of Lecture 12, Section 3.7 with tab buttons attached.
- `JSplitPane` places two components side by side horizontally or vertically and lets the user divide the space by dragging the divider between them. It is created as in `new JSplitPane(JSplitPane.HORIZONTAL_SPLIT, fileList, editor)`.
- `JScrollPane` adds scroll bars when the component inside is larger than the visible area. This is where the `JTextArea` of Lecture 12, Section 4.1, the `JList` of Section 1.3, and the `JTable` of Section 3.2 go. Putting a `JTable` in a `JScrollPane` automatically attaches the column-name header above the scrolling area.

### 3.4 Borders and Look and Feel

A **border** is an object that draws lines, a title, or empty space along the edges of a component. A border is not itself a component; it is created with the static methods of `BorderFactory` and attached with `setBorder()` [3]. A border occupies as much of the component's edge as it needs to draw itself, and these widths are called its insets. Layout managers place child components only in the inner area left after the insets. For example, `createEmptyBorder(5, 10, 5, 10)` leaves 5, 10, 5, and 10 pixels of empty space at the top, left, bottom, and right, and this empty border is the most common way to leave a margin inside a panel.

The appearance of Swing components is drawn by UI delegate objects (Section 3.1), and which UI delegates to use is decided by the **look and feel**. If nothing is set, the Metal look and feel, which looks the same on every platform, is used [4]. The look and feel is changed with `UIManager.setLookAndFeel(className)`, and since a component obtains its UI delegate from the look and feel current when it is created, the change must come at the very start of the program [4]. The preferred size of the same component differs from one look and feel to another. As seen in Lecture 12, Section 3.5, layout managers compute positions from preferred sizes, so a screen using layout managers is laid out again properly when the look and feel changes. A screen whose sizes are fixed with absolute positioning (Lecture 12, Section 3.4), by contrast, easily clips text when the look and feel or font changes.

---

<br>

## 4. Graphics

### 4.1 The Coordinate System and paintComponent()

To draw directly on a component, create a class that extends `JPanel` and override `paintComponent(Graphics g)`. Swing calls this method when the component needs to be drawn and passes as its argument a `Graphics` object, the tool for drawing. All drawing code goes in this method [5].

In the coordinate system of `Graphics`, the top-left corner of the component is the origin (0, 0), x grows to the right, and y grows downward. The unit is the pixel. Note that unlike mathematical coordinates, y grows downward. Coordinates are relative to the component, not to the frame or the screen, so the drawing code need not change when the panel is moved elsewhere.

```text
(0,0) ──────────────► x
  │
  │      (130,10) ┌──────────┐
  │               │          │ height 50
  │               └──────────┘
  │                  width 80
  ▼
  y
```

*Figure 4. The coordinate system of a component and drawRect(130, 10, 80, 50)*

> **[Computer Graphics]** In computer graphics such coordinates are called screen (device) coordinates, and the process of turning shapes into a grid of pixels is called rasterization.

### 4.2 Drawing Methods of Graphics

The following panel draws shapes and a string with the typical methods of `Graphics`. Instead of showing a window on the screen, the panel was painted into an image and saved to a file.

```java
import javax.swing.*;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import javax.imageio.ImageIO;

public class Drawing extends JPanel {
    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);                                       // clear the background first
        g.setColor(Color.BLUE);
        g.drawLine(10, 10, 110, 60);                                   // line
        g.drawRect(130, 10, 80, 50);                                   // outline of a rectangle
        g.setColor(Color.ORANGE);
        g.fillOval(230, 10, 80, 50);                                   // filled oval
        g.setColor(Color.MAGENTA);
        g.fillArc(330, 10, 60, 60, 0, 270);                            // sector from 0 to 270 degrees
        g.setColor(Color.DARK_GRAY);
        g.drawPolygon(new int[] {20, 70, 120}, new int[] {150, 90, 150}, 3);
        g.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 20));
        g.drawString("Hello Graphics", 140, 125);                      // baseline starts at (140, 125)

        Graphics2D g2 = (Graphics2D) g;                                // more features
        g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g2.setStroke(new BasicStroke(4));
        g2.setColor(new Color(0, 128, 0));
        g2.drawOval(320, 90, 70, 60);
    }

    public static void main(String[] args) throws Exception {
        Drawing d = new Drawing();
        d.setBackground(Color.WHITE);
        d.setSize(400, 160);
        BufferedImage img = new BufferedImage(400, 160, BufferedImage.TYPE_INT_RGB);
        Graphics2D g = img.createGraphics();
        d.paint(g);                                                    // paint into an image instead of the screen
        g.dispose();
        ImageIO.write(img, "png", new File(args[0]));
        System.out.println("pixel at (270, 35): " + Integer.toHexString(img.getRGB(270, 35) & 0xFFFFFF));
        System.out.println("pixel at (5, 150):  " + Integer.toHexString(img.getRGB(5, 150) & 0xFFFFFF));
    }
}
```

```text
pixel at (270, 35): ffc800
pixel at (5, 150):  ffffff
```

![Figure 5. Shapes and a string drawn with Graphics and Graphics2D](../../images/Lec16_Graphics-Primitives.png)

*Figure 5. Shapes and a string drawn with Graphics and Graphics2D*

| Method | What it draws |
|:-----|:-----|
| `drawLine(x1, y1, x2, y2)` | A line from (x1, y1) to (x2, y2) |
| `drawRect(x, y, w, h)`, `fillRect(...)` | The outline or the filled area of a rectangle whose top-left corner is (x, y), with width w and height h |
| `drawOval(x, y, w, h)`, `fillOval(...)` | The ellipse inscribed in that rectangle |
| `drawArc(x, y, w, h, start, angle)`, `fillArc(...)` | An arc or sector that is part of the ellipse (angles counterclockwise from 3 o'clock) |
| `drawPolygon(xs, ys, n)`, `fillPolygon(...)` | A polygon joining n vertices |
| `drawString(s, x, y)` | A string whose baseline starts at (x, y) |
| `drawImage(img, x, y, observer)` | An image |
| `setColor(c)`, `setFont(f)` | The color and font for what is drawn next |

*Table 2. Main methods of Graphics*

Methods starting with `draw` draw only the outline, and methods starting with `fill` fill the inside too. An ellipse is specified not by its center and radii but by the rectangle that encloses it, so `fillOval(230, 10, 80, 50)` is an ellipse centered at (270, 35). The first output line shows that the color of that center pixel is orange (`ffc800`: red 255, green 200, blue 0), and the second line shows that a place where nothing was drawn has the background color white. `fillArc(330, 10, 60, 60, 0, 270)` fills 270 degrees counterclockwise from 3 o'clock (0 degrees), giving a sector with the lower-right quarter missing. The y of `drawString` is the position of the baseline, not the top of the text, so most of the characters are drawn above y.

The actual type of the object `paintComponent()` receives is `Graphics2D`, a subclass of `Graphics`. Casting to it gives further features such as line width (`setStroke`), antialiasing that reduces jagged edges (`setRenderingHint`), and coordinate transformations. The green ellipse in Figure 5 was drawn with a line width of 4 and antialiasing, so its outline is smoother than the other shapes.

### 4.3 The Flow of Repainting

A program never calls `paintComponent()` directly. When a window first appears, when a hidden part becomes visible again, or when the size changes, Swing requests painting on its own, and when the program has changed what the picture contains, it calls `repaint()` to request a repaint. `repaint()` does not paint at once; it records the area to repaint, puts a request into the EDT's queue, and returns. Requests made several times within a short time may be merged into one.

```mermaid
flowchart TD
    R["repaint() call<br>possible from any thread"] --> Q["The repaint request enters the EDT's queue"]
    Q --> P["The EDT calls paint(g)"]
    P --> PC["paintComponent(g)<br>background and contents"]
    P --> PB["paintBorder(g)<br>border"]
    P --> CH["paintChildren(g)<br>contained components"]
```

*Figure 6. The repaint flow from repaint() to paintComponent()*

When the EDT handles the request, the component's `paint()` is called, and Swing's `paint()` divides the work into calls to `paintComponent()`, `paintBorder()`, and `paintChildren()`, in that order [5]. So drawing code must go in `paintComponent()`, not `paint()`, for the border and child components to be drawn properly on top of it. The first statement of `paintComponent()`, `super.paintComponent(g)`, fills the background of an opaque component with its background color. Leaving this call out leaves earlier drawings unerased, producing ghost images.

The important conclusion of this structure is that the state of the picture must be stored in fields. `paintComponent()` can be called again at any time, so each time this method must draw the whole picture from scratch from the state stored in fields. Drawing directly on an object obtained with `getGraphics()` in a listener makes that drawing disappear the moment the window is hidden and shown again.

### 4.4 Animation with Swing Timers

Animation is the repetition of changing the state of the picture at regular intervals and calling `repaint()`. It can be done by repeating `sleep()` in a thread as in Lecture 13, but with `javax.swing.Timer` the action events occur on the EDT at the set interval, so components can be changed safely [6].

```java
import javax.swing.*;

public class TimerAnim {
    static int x = 0, ticks = 0;

    public static void main(String[] args) throws Exception {
        long t0 = System.nanoTime();
        Timer timer = new Timer(100, null);                            // every 0.1 s
        timer.addActionListener(e -> {
            x += 10;                                                   // where the position moves and repaint() is called
            ticks++;
            System.out.printf("tick %d at ~%d ms on %s, x = %d%n", ticks,
                    Math.round((System.nanoTime() - t0) / 1e6 / 100) * 100,
                    Thread.currentThread().getName(), x);
            if (ticks == 5) timer.stop();
        });
        timer.start();
        Thread.sleep(800);
        System.out.println("running after stop? " + timer.isRunning());
    }
}
```

```text
tick 1 at ~100 ms on AWT-EventQueue-0, x = 10
tick 2 at ~200 ms on AWT-EventQueue-0, x = 20
tick 3 at ~400 ms on AWT-EventQueue-0, x = 30
tick 4 at ~500 ms on AWT-EventQueue-0, x = 40
tick 5 at ~600 ms on AWT-EventQueue-0, x = 50
running after stop? false
```

`new Timer(100, listener)` is a timer that calls the listener every 0.1 seconds; it is started with `start()` and stopped with `stop()`. Every tick in the output ran on `AWT-EventQueue-0`, that is, the EDT. In a real animation the listener would change `x` and then call `repaint()`, and `paintComponent()` would draw the shape at the position in field `x`. As the third tick running at about 400 milliseconds in this run shows, the timer's interval is not exact and the tick times vary from run to run, and ticks come later still when the EDT is busy with other events. So when the exact speed of motion matters, the position is computed from the time actually elapsed (`System.nanoTime()`), not from the number of ticks. `stop()` was called on the fifth tick, so the listener is not called after that and `isRunning()` is `false`.

The listener of a Swing timer runs on the EDT, so it must finish quickly (Lecture 12, Section 5.7). If a long computation is needed, use a `SwingWorker` alongside it (Lecture 12, Section 5.8).

### 4.5 Drawing with the Mouse

A paint program in which lines follow the dragged mouse follows the principle of Section 4.3 exactly. The mouse listener only changes the state of the picture (the list of points) and requests `repaint()`, and the actual drawing is done by `paintComponent()` from the state.

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;

public class MouseDraw extends JPanel {
    private final List<Point> points = new ArrayList<>();             // remember the state of the drawing
    int repaints = 0;

    MouseDraw() {
        MouseAdapter handler = new MouseAdapter() {
            @Override public void mousePressed(MouseEvent e) { points.clear(); points.add(e.getPoint()); requestRepaint(); }
            @Override public void mouseDragged(MouseEvent e) { points.add(e.getPoint()); requestRepaint(); }
        };
        addMouseListener(handler);
        addMouseMotionListener(handler);                               // drags go to the motion listener
    }

    void requestRepaint() { repaints++; repaint(); }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        for (int i = 1; i < points.size(); i++) {
            Point a = points.get(i - 1), b = points.get(i);
            g.drawLine(a.x, a.y, b.x, b.y);
        }
    }

    public static void main(String[] args) {
        MouseDraw p = new MouseDraw();
        p.setSize(200, 100);
        long when = System.currentTimeMillis();
        p.dispatchEvent(new MouseEvent(p, MouseEvent.MOUSE_PRESSED, when, 0, 10, 10, 1, false, MouseEvent.BUTTON1));
        for (int x = 20; x <= 60; x += 10)
            p.dispatchEvent(new MouseEvent(p, MouseEvent.MOUSE_DRAGGED, when, InputEvent.BUTTON1_DOWN_MASK,
                    x, 10 + x / 2, 0, false, MouseEvent.NOBUTTON));
        System.out.println("points " + p.points.size() + ", segments " + (p.points.size() - 1)
                + ", repaint requests " + p.repaints);
        System.out.println("last point " + p.points.get(p.points.size() - 1));
    }
}
```

```text
points 6, segments 5, repaint requests 6
last point java.awt.Point[x=60,y=40]
```

`MouseAdapter` implements both `MouseListener` and `MouseMotionListener` (Lecture 12, Section 5.5), so the same object is registered with both `addMouseListener()` and `addMouseMotionListener()`. `mousePressed()`, called when the button is pressed, clears the list and adds the first point, and `mouseDragged()`, called while moving with the button held, adds points one by one. The program above delivered a press at (10, 10) and five drags up to (60, 40) (Lecture 12, Section 5.10), so there are 6 points and 5 segments joining neighboring points, and a `repaint()` was requested for each event, 6 requests in all. `paintComponent()` joins each pair of neighboring points with `drawLine()` to draw an unbroken curve. To keep several strokes, store a list of point lists.

### 4.6 Font Metrics and Color Transparency

A font is created with `new Font(name, style, size)`. Using a logical font such as `Font.SANS_SERIF`, `Font.SERIF`, or `Font.MONOSPACED` as the name maps it to an actual font available on the running platform. The style is `Font.PLAIN`, `Font.BOLD`, or `Font.ITALIC`, which can be combined as in `Font.BOLD | Font.ITALIC`, and the size is in points. Placing a string exactly requires the measurements of characters in that font, and the `FontMetrics` returned by `g.getFontMetrics()` provides them [7].

- **Ascent:** the distance from the baseline to the top of most alphanumeric characters
- **Descent:** the distance from the baseline to the bottom of characters that descend, such as g and y
- **Leading:** the space left between the descent of one line and the ascent of the next
- `getHeight()`: the sum of leading, ascent, and descent, the distance between the baselines of adjacent lines
- `stringWidth(s)`: the advance width of the string, the distance from its start to where a following string would continue

```java
import javax.swing.*;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import javax.imageio.ImageIO;

public class TextMetrics extends JPanel {
    static final String TEXT = "Hello, Swing";

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Graphics2D g2 = (Graphics2D) g;
        g2.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);
        g2.setFont(new Font(Font.SANS_SERIF, Font.BOLD, 24));
        FontMetrics fm = g2.getFontMetrics();                                    // metrics of the current font
        int w = getWidth(), h = 90;                                              // center in the top 90-pixel band
        int x = (w - fm.stringWidth(TEXT)) / 2;
        int baseline = (h - (fm.getAscent() + fm.getDescent())) / 2 + fm.getAscent();
        g2.setColor(new Color(200, 200, 255));
        g2.fillRect(x, baseline - fm.getAscent(), fm.stringWidth(TEXT), fm.getAscent() + fm.getDescent());
        g2.setColor(Color.RED);
        g2.drawLine(0, baseline, w, baseline);                                   // the baseline
        g2.setColor(Color.BLACK);
        g2.drawString(TEXT, x, baseline);
        if (getClientProperty("print") != null)
            System.out.printf("ascent %d, descent %d, leading %d, height %d, width %d -> x %d, baseline %d%n",
                    fm.getAscent(), fm.getDescent(), fm.getLeading(), fm.getHeight(), fm.stringWidth(TEXT), x, baseline);

        g2.setColor(Color.BLUE);
        g2.fillRect(20, 100, 120, 40);
        g2.setColor(new Color(255, 0, 0, 128));                                  // red with alpha 128
        g2.fillRect(80, 110, 120, 40);
        g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 0.25f));   // 25% opacity for everything drawn next
        g2.setColor(Color.GREEN.darker());
        g2.fillRect(160, 100, 100, 40);
    }

    public static void main(String[] args) throws Exception {
        TextMetrics p = new TextMetrics();
        p.putClientProperty("print", true);
        p.setBackground(Color.WHITE);
        p.setSize(300, 160);
        BufferedImage img = new BufferedImage(300, 160, BufferedImage.TYPE_INT_RGB);
        Graphics2D g = img.createGraphics(); p.paint(g); g.dispose();
        for (int[] q : new int[][] {{30, 120}, {100, 130}, {170, 145}, {190, 120}, {230, 120}})
            System.out.printf("pixel (%d, %d) = %06x%n", q[0], q[1], img.getRGB(q[0], q[1]) & 0xFFFFFF);
        if (args.length > 0) ImageIO.write(img, "png", new File(args[0]));
    }
}
```

```text
ascent 24, descent 6, leading 0, height 30, width 153 -> x 73, baseline 54
pixel (30, 120) = 0000ff
pixel (100, 130) = 80007f
pixel (170, 145) = ff7f7f
pixel (190, 120) = bf8c5f
pixel (230, 120) = bfecbf
```

![Figure 7. A string centered in a band with its baseline, and overlapping translucent colors](../../images/Lec16_Text-and-Alpha.png)

*Figure 7. A string centered in a band with its baseline, and overlapping translucent colors*

With W and H the width and height of the area, w the width of the string, and a and d the ascent and descent, the arguments of `drawString()` that center the string in the area are as follows.

```math
x = \left\lfloor \frac{W - w}{2} \right\rfloor, \qquad y_{b} = \left\lfloor \frac{H - (a + d)}{2} \right\rfloor + a
```

Horizontally the leftover width is split between the two sides, so x = (300 - 153) / 2 = 73 (integer division). Vertically, the band the characters occupy, ascent plus descent 24 + 6 = 30 pixels, is placed in the middle of the 90-pixel band. The top of the character band is (90 - 30) / 2 = 30, and since the y of `drawString()` is the baseline (Section 4.2), adding the ascent gives the baseline's y, 30 + 24 = 54. The blue box in Figure 7 is the band from ascent to descent, and the red line is the baseline at y = 54. Passing the band's middle y = 45 directly to `drawString()` draws all the characters above that line, shifting the text upward. In this run the leading is 0 so the height is 30, but when writing several lines, `getHeight()` is used as the distance between lines. Metrics depend on the actual font the logical font maps to, so the numbers in the output are only those of SansSerif bold 24 points on a JDK on macOS. Positions are always computed with `FontMetrics`, never fixed as constants.

A color is created with `new Color(r, g, b)`, setting the intensities of red, green, and blue in 0-255, and a fourth argument, the **alpha**, sets its opacity as well. Alpha 255 is fully opaque and 0 fully transparent. Drawing with a translucent color makes the resulting pixel a mix of the new color S and the original pixel D in proportion to alpha.

```math
C = \alpha S + (1 - \alpha) D, \qquad \alpha = \frac{a}{255}
```

Drawing red (255, 0, 0) with alpha 128 over blue (0, 0, 255) gives α = 128 / 255 ≈ 0.502, so the red component is 0.502 × 255 ≈ 128 and the blue component 0.498 × 255 ≈ 127, producing `80007f`, that is (128, 0, 127), in the output. Over white, the green and blue components become 0.498 × 255 ≈ 127, giving `ff7f7f`. `AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 0.25f)` multiplies everything drawn afterwards by an opacity of 25%. At (230, 120), where `Color.GREEN.darker()`, that is (0, 178, 0), is drawn over white with this setting, red is 0.75 × 255 ≈ 191 (`bf`) and green 0.25 × 178 + 0.75 × 255 ≈ 236 (`ec`). The difference is that a color with alpha applies to that one color, while an `AlphaComposite` applies to all drawing after it.

### 4.7 Images, Clips, and Double Buffering

The method that draws images is `drawImage()` of Table 2. An image in a file is read with `ImageIO.read(file)` into a `BufferedImage` and drawn at its original size with `drawImage(img, x, y, null)` or with a new width and height with `drawImage(img, x, y, w, h, null)`. The last argument is an `ImageObserver` to be notified while an image is still loading, and `null` may be passed for a `BufferedImage` already in memory. To attach a small image such as an icon to a label or button, use the `ImageIcon` of Lecture 12, Section 4.1.

A `BufferedImage` is an image that can also be drawn on instead of the screen. Drawing on the image with the `Graphics2D` obtained from `createGraphics()` leaves the result in the image. The paint program of Section 4.5 stored the list of points and drew every segment on each repaint, so painting slows down as the drawing grows. The following program accumulates what has been drawn in one image, and `paintComponent()` draws that image at once.

```java
import javax.swing.*;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import javax.imageio.ImageIO;

public class ImageCanvas extends JPanel {
    private final BufferedImage layer = new BufferedImage(200, 100, BufferedImage.TYPE_INT_ARGB);   // an image that accumulates the drawing
    int cellsDrawn;

    void stamp(int x, int y) {                                                   // draw into the image, then request a repaint
        Graphics2D g = layer.createGraphics();
        g.setColor(Color.RED);
        g.fillOval(x - 5, y - 5, 10, 10);
        g.dispose();
        repaint(x - 5, y - 5, 10, 10);                                           // only the changed area
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Rectangle clip = g.getClipBounds();                                      // the area that must be repainted
        cellsDrawn = 0;
        g.setColor(new Color(230, 230, 230));
        for (int y = 0; y < 100; y += 10)
            for (int x = 0; x < 200; x += 10)
                if (clip == null || clip.intersects(x, y, 10, 10)) {             // skip cells outside the clip
                    g.drawRect(x, y, 10, 10);
                    cellsDrawn++;
                }
        g.drawImage(layer, 0, 0, null);                                          // the whole accumulated drawing at once
    }

    public static void main(String[] args) throws Exception {
        ImageCanvas c = new ImageCanvas();
        c.setBackground(Color.WHITE);
        c.setSize(200, 100);
        c.stamp(20, 20); c.stamp(100, 50); c.stamp(180, 80);
        System.out.println("double buffered " + c.isDoubleBuffered() + ", showing " + c.isShowing());

        BufferedImage screen = new BufferedImage(200, 100, BufferedImage.TYPE_INT_RGB);
        Graphics2D g = screen.createGraphics();
        c.paint(g);
        System.out.println("full paint: cells " + c.cellsDrawn + ", pixel (100,50) = "
                + Integer.toHexString(screen.getRGB(100, 50) & 0xFFFFFF));
        g.setClip(95, 45, 10, 10);                                               // the clip that repaint(95, 45, 10, 10) produces
        c.paint(g);
        System.out.println("clipped paint: cells " + c.cellsDrawn);
        g.dispose();

        File f = new File("canvas.png");
        ImageIO.write(screen, "png", f);
        BufferedImage back = ImageIO.read(f);                                    // read it back from the file
        BufferedImage big = new BufferedImage(400, 200, BufferedImage.TYPE_INT_RGB);
        Graphics2D bg = big.createGraphics();
        bg.drawImage(back, 0, 0, 400, 200, null);                                // draw it stretched to twice the size
        bg.dispose();
        System.out.println("read " + back.getWidth() + "x" + back.getHeight() + ", scaled pixel (200,100) = "
                + Integer.toHexString(big.getRGB(200, 100) & 0xFFFFFF));
    }
}
```

```text
double buffered true, showing false
full paint: cells 200, pixel (100,50) = ff0000
clipped paint: cells 4
read 200x100, scaled pixel (200,100) = ff0000
```

`stamp()` draws a dot on the image and then requests a repaint of only the changed area with `repaint(x - 5, y - 5, 10, 10)`. `repaint()` with an area adds that area to the list of dirty regions and repaints after all pending events have been dispatched [8]. When repainting, Swing makes that area the **clip** of the `Graphics`, so anything drawn outside the clip does not reach the screen. Drawing outside the clip has no effect on the result, so when painting is heavy, `getClipBounds()` tells where the clip is and the parts outside it can be skipped. In the output, a full paint drew all 200 grid cells, while with the clip that `repaint(95, 45, 10, 10)` produces, only the 4 cells overlapping the clip were drawn. This is because the 10 × 10 clip spans the cells with x in 90-100 and 100-110 horizontally and y in 40-50 and 50-60 vertically.

`isShowing()` is `false` on the first output line because this panel is not attached to a window, and in that case `repaint()` schedules nothing. So this program called `paint()` directly to check the result. The last line is the result of writing the drawing to a PNG file, reading it back with `ImageIO.read()`, and drawing it stretched to 400 × 200; the red dot originally at (100, 50) was drawn at (200, 100).

> **Definition:** **Double buffering** is a method of drawing not directly on the screen but first into an invisible buffer and then copying the finished picture to the screen at once. Drawing directly on the screen briefly shows the intermediate state between clearing the background and finishing the contents, so the picture flickers, but with a buffer the user sees only the finished picture.

`JPanel` turns double buffering on in its default constructor (`double buffered true` in the output), and if an ancestor of a buffered component is also buffered, the ancestor's buffer is used [8]. This is why the paint program of Section 4.5, drawing inside a panel, does not flicker. In Swing, the purpose of creating a `BufferedImage` directly is not to remove flicker but, as in the program above, to preserve what has been drawn so that repainting is cheap, or to save it to a file.

---

<br>

## 5. Common Mistakes

| Mistake | What happens | How to fix it |
|:-----|:-----|:-----|
| Not putting radio buttons in a `ButtonGroup` | Several buttons are selected together | Put the buttons of which only one may be selected in one `ButtonGroup` |
| Trying to `add()` a `ButtonGroup` to a container | It is not a component, so a compile error occurs | Attach each radio button to the screen separately |
| Handling list selection events without checking `getValueIsAdjusting()` | The same handling runs many times while dragging | Handle only events after adjustment ends |
| Treating the return value of a confirm dialog as `true` or `false` | It is an integer constant, so the comparison is wrong | Compare with `JOptionPane.YES_OPTION` and the like, and handle `CLOSED_OPTION` too |
| Not calling the model's `fire...` method after changing table data | The change does not appear on the screen | Call the `fireTable...()` method that matches the changed range |
| Drawing by overriding `paint()` | The border and child components are not drawn properly | Override `paintComponent()` |
| Forgetting `super.paintComponent(g)` in `paintComponent()` | The background is not cleared and ghost images remain | Call it as the first statement |
| Calling `paintComponent()` directly or drawing on `getGraphics()` | The drawing disappears when the component is repainted | Keep the state in fields and call `repaint()` |
| Changing state or computing at length in `paintComponent()` | Results differ on every paint and the screen slows down | Change state in listeners or timers, and let painting only paint |
| Thinking y grows upward as in mathematics | The picture is drawn upside down | Remember that y grows downward |
| Enabling and disabling a menu item and a tool-bar button separately | The states of the two components diverge | Build both from the same `Action` and use the `Action`'s `setEnabled()` |
| Changing the look and feel after creating components | Components already created keep the old look | Change it at the very start of the program |
| Taking the top of the text as the y of `drawString()` | The text is shifted upward | Compute baseline = top of the character band + ascent |
| Computing an animation's position from the number of ticks | Motion slows down when the EDT is busy | Multiply the actual elapsed time by the velocity |
| Waiting with `Thread.sleep()` in a timer listener | The EDT stops, freezing the screen and input | Leave the next frame to the timer |

*Table 3. Common mistakes with Swing components and graphics*

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Selection components | Check boxes, radio buttons, and combo boxes raise `ItemEvent`s, lists raise `ListSelectionEvent`s, and sliders raise `ChangeEvent`s. |
| ButtonGroup | It is a logical device that ties radio buttons together so that only one of them is selected, and it is not attached to the screen. |
| Menus | They consist of the three levels `JMenuBar`, `JMenu`, and `JMenuItem`, and menu items raise action events. |
| JOptionPane | It shows message, confirm, and input dialogs with static methods and returns confirm results as integer constants. |
| Modal dialog | The owner window cannot be operated until it closes, and `setVisible(true)` does not return. |
| Models and views | The data and state of a component are kept in a model, which notifies the views with events when it changes. |
| TableModel | It provides the number of rows, the number of columns, and the cell values, and announces data changes to the table with `fireTable...()`. |
| Coordinate system | It is a pixel coordinate system with the top-left corner of the component at (0, 0), x growing to the right and y growing downward. |
| paintComponent | It is the method that holds the drawing code; it calls `super.paintComponent(g)` first and draws everything from the state in fields every time. |
| repaint | It only requests a repaint and returns, and the EDT later calls `paintComponent()` through `paint()`. |
| Swing timer | It raises action events on the EDT at set intervals, making animation safe. |
| Action | It bundles the code to run with a name, tool tip, and enabled state so that menu items and buttons share them. |
| Borders and look and feel | A border occupies space equal to its insets, and the look and feel is set before components are created. |
| FontMetrics | It gives the ascent, descent, leading, and string width, and the vertically centered baseline is the top of the character band plus the ascent. |
| Alpha | The result of a translucent color is a mix of the new and the original color in the proportions α and 1 - α. |
| Clip and double buffering | The clip is the area to repaint, and double buffering removes flicker by finishing the drawing in a buffer and copying it at once. |

---

<br>

## Self-Check Questions

1. **ButtonGroup:** Three radio buttons were attached to the screen without being put in a `ButtonGroup`. What are the states of the two buttons after clicking Small and then Large?

   <details>
   <summary>Answer</summary>

   Both are selected. A `JRadioButton` on its own is selected independently, like a check box, and deselecting the other buttons is the job of the `ButtonGroup`. To allow only one to be selected, the three buttons must be `add()`ed to the same `ButtonGroup`.

   </details>

2. **TableModel:** If `fireTableRowsUpdated(r, r)` is deleted from `setValueAt()` of the `ScoreModel` in Section 3.2, how do the program's output and the screen each change?

   <details>
   <summary>Answer</summary>

   The model's listeners are not called, so the line `model changed: rows 1-1, type 0` disappears from the output. The model's value did change, so `Lee after edit: 65 pass=yes`, read with `getValueAt()`, stays the same. But the `JTable` on the screen receives no change notification, so it may show the old value until that cell is repainted for some other reason. So that data and screen do not diverge, always notify after changing the model.

   </details>

3. **Coordinates:** What arguments must be passed to `fillOval` to fill a circle of diameter 40 at the exact center of a panel 200 wide and 100 high?

   <details>
   <summary>Answer</summary>

   `fillOval(80, 30, 40, 40)`. An ellipse is specified by the top-left coordinates, width, and height of the enclosing rectangle. For the center of the circle to be the panel's center (100, 50), the top-left corner of the rectangle is (100 - 20, 50 - 20) = (80, 30), and the width and height are the diameter 40.

   </details>

4. **Repainting:** A program that puts a dot wherever the mouse is clicked draws directly in the listener with `getGraphics().fillOval(...)`. The dots appear at first, but all of them disappear after the window is minimized and restored. Explain why and how to fix it.

   <details>
   <summary>Answer</summary>

   When the window reappears, Swing calls `paintComponent()` to repaint the component, but the positions of the dots are stored nowhere, so `super.paintComponent(g)` fills the background and nothing else is drawn. Storing the clicked positions in a list field, calling `repaint()`, and drawing every point in the list in `paintComponent()` keeps the dots however often the component is repainted (Sections 4.3 and 4.5).

   </details>

5. **Swing timers:** An animation is to move a ball 5 pixels to the right every 0.05 seconds. Explain the difference between building it with a `Thread` and `sleep(50)` and building it with `javax.swing.Timer`, in terms of the thread on which the code that changes the ball's position runs.

   <details>
   <summary>Answer</summary>

   With a `Thread` and `sleep(50)`, the code that changes the position runs on a separate thread, so it shares fields with `paintComponent()`, which runs on the EDT, and synchronization must be considered; changing components directly also breaks Swing's threading rule. The listener of `javax.swing.Timer` runs on the EDT, so changing the position and calling `repaint()` happen one after another on the same thread as painting, which is safe (Section 4.4). The listener must still finish quickly.

   </details>

6. **Centering text:** A string is to be drawn at the exact center of an area 200 wide and 60 high. If in that font the string's `stringWidth` is 120, the ascent 20, and the descent 5, what x and y are passed to `drawString()`?

   <details>
   <summary>Answer</summary>

   x = (200 - 120) / 2 = 40. The character band is 20 + 5 = 25 high, so its top is (60 - 25) / 2 = 17 (integer division), and since y is the baseline, adding the ascent gives 17 + 20 = 37. Passing 30, the vertical middle of the area, as y draws the text above 30, shifting it upward.

   </details>

---

<br>

## References

1. Oracle, "How to Use Actions," *The Java Tutorials: Creating a GUI With Swing, Using Other Swing Features*. https://docs.oracle.com/javase/tutorial/uiswing/misc/action.html
2. Oracle, "How to Use Models," *The Java Tutorials: Creating a GUI With Swing, Using Swing Components*. https://docs.oracle.com/javase/tutorial/uiswing/components/model.html
3. Oracle, "How to Use Borders," *The Java Tutorials: Creating a GUI With Swing, Using Swing Components*. https://docs.oracle.com/javase/tutorial/uiswing/components/border.html
4. Oracle, "How to Set the Look and Feel," *The Java Tutorials: Creating a GUI With Swing, Modifying the Look and Feel*. https://docs.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html
5. Oracle, "A Closer Look at the Paint Mechanism," *The Java Tutorials: Creating a GUI With Swing, Performing Custom Painting*. https://docs.oracle.com/javase/tutorial/uiswing/painting/closer.html
6. Oracle, "How to Use Swing Timers," *The Java Tutorials: Creating a GUI With Swing, Using Other Swing Features*. https://docs.oracle.com/javase/tutorial/uiswing/misc/timer.html
7. Oracle, "FontMetrics (Java SE 21 & JDK 21)," *Java Platform, Standard Edition 21 API Specification*. https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/FontMetrics.html
8. Oracle, "JComponent (Java SE 21 & JDK 21)," *Java Platform, Standard Edition 21 API Specification*. https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/JComponent.html
