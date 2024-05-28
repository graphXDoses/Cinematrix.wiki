# Intro

`Markdown` is a lightweight markup language for creating formatted text using a plain-text editor.

For basics check [here](https://www.markdownguide.org/basic-syntax/).

## Example

The following `Markdown` example:

<table>
  <tbody>
    <tr>
      <td>Use Case Name</th>
      <td>Login (UC01)</th>
    </tr>
    <tr>
      <td colspan="2">Brief Description</td>
    </tr>
    <tr>
      <td colspan="2">
        The use case presents the steps to be followed when a user wants to enter the system. The user enters his/her credentials, and the system, either: (a) authenticates him/her successfully redirecting the user to professor or student main form; or (b) fail to authenticate him/her, asking to re-enter credentials, or lock the account after 3 unsuccessful attempts.
      </td>
    </tr>
    <tr>
      <td colspan="2">Flow of Events</td>
    </tr>
    <tr>
      <td colspan="2">Basic Flow</td>
    </tr>
    <tr>
      <td>1</td>
      <td>User selects to login</td>
    </tr>
    <tr>
      <td>2</td>
      <td>System shows the “Login Form” (UI-01)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>User enters username and password</td>
    </tr>
    <tr>
      <td>4</td>
      <td>System checks if username exists</td>
    </tr>
    <tr>
      <td>5</td>
      <td>The username exists. System checks if password is correct</td>
    </tr>
    <tr>
      <td>6</td>
      <td>The password is correct. System gets the role of the user</td>
    </tr>
    <tr>
      <td>7</td>
      <td>The user is student. System shows the “Student Main Form” (UI-03)</td>
    </tr>
    <tr>
      <td colspan="2">Alternative Flow</td>
    </tr>
    <tr>
      <td>5a1</td>
      <td>The username does not exist. Show error message</td>
    </tr>
    <tr>
      <td>5a2</td>
      <td>Go to step-2 of basic flow</td>
    </tr>
    <tr>
      <td>6a1</td>
      <td>The password is not correct, and number of failed attempts is less than 3. Show error message</td>
    </tr>
    <tr>
      <td>6a2</td>
      <td>Go to step-2 of basic flow</td>
    </tr>
    <tr>
      <td>6b1</td>
      <td>The password is not correct, and number of failed attempts equals 3. Show error message</td>
    </tr>
    <tr>
      <td>6b2</td>
      <td>Call UC02 “Lock Account”</td>
    </tr>
    <tr>
      <td>7a1</td>
      <td>The user is professor. System shows the “Professor Main Form” (UI-02)</td>
    </tr>
    <tr>
      <td>Preconditions</td>
      <td></td>
    </tr>
    <tr>
      <td>Post-Conditions</td>
      <td>
        One of the following post-conditions is going to be met in the end of UC01 execution:
        <ul>
          <li>UI-03 “Student Main Form” is shown, and the user is validated</li>
          <li>UI-02 “Professor Main Form” is shown, and the user is validated</li>
          <li>UC02 “Lock Account” is called</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

has been created with a file saved as `UC01.md`, that contains the following:

```html
<table>
  <tbody>
    <tr>
      <td>Use Case Name</th>
      <td>Login (UC01)</th>
    </tr>
    <tr>
      <td colspan="2">Brief Description</td>
    </tr>
    <tr>
      <td colspan="2">
        The use case presents the steps to be followed when a user wants to enter the system. The user enters his/her credentials, and the system, either: (a) authenticates him/her successfully redirecting the user to professor or student main form; or (b) fail to authenticate him/her, asking to re-enter credentials, or lock the account after 3 unsuccessful attempts.
      </td>
    </tr>
    <tr>
      <td colspan="2">Flow of Events</td>
    </tr>
    <tr>
      <td colspan="2">Basic Flow</td>
    </tr>
    <tr>
      <td>1</td>
      <td>User selects to login</td>
    </tr>
    <tr>
      <td>2</td>
      <td>System shows the “Login Form” (UI-01)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>User enters username and password</td>
    </tr>
    <tr>
      <td>4</td>
      <td>System checks if username exists</td>
    </tr>
    <tr>
      <td>5</td>
      <td>The username exists. System checks if password is correct</td>
    </tr>
    <tr>
      <td>6</td>
      <td>The password is correct. System gets the role of the user</td>
    </tr>
    <tr>
      <td>7</td>
      <td>The user is student. System shows the “Student Main Form” (UI-03)</td>
    </tr>
    <tr>
      <td colspan="2">Alternative Flow</td>
    </tr>
    <tr>
      <td>5a1</td>
      <td>The username does not exist. Show error message</td>
    </tr>
    <tr>
      <td>5a2</td>
      <td>Go to step-2 of basic flow</td>
    </tr>
    <tr>
      <td>6a1</td>
      <td>The password is not correct, and number of failed attempts is less than 3. Show error message</td>
    </tr>
    <tr>
      <td>6a2</td>
      <td>Go to step-2 of basic flow</td>
    </tr>
    <tr>
      <td>6b1</td>
      <td>The password is not correct, and number of failed attempts equals 3. Show error message</td>
    </tr>
    <tr>
      <td>6b2</td>
      <td>Call UC02 “Lock Account”</td>
    </tr>
    <tr>
      <td>7a1</td>
      <td>The user is professor. System shows the “Professor Main Form” (UI-02)</td>
    </tr>
    <tr>
      <td>Preconditions</td>
      <td></td>
    </tr>
    <tr>
      <td>Post-Conditions</td>
      <td>
        One of the following post-conditions is going to be met in the end of UC01 execution:
        <ul>
          <li>UI-03 “Student Main Form” is shown, and the user is validated</li>
          <li>UI-02 “Professor Main Form” is shown, and the user is validated</li>
          <li>UC02 “Lock Account” is called</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
```
