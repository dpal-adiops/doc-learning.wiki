# Setup environment
`npx create-react-app client`
* Remove the logo, App.css file.
* Clean App.jsx 
* Type rafce for creating react arrow functional component export with ES7 react redux snippets extension.
* `npm install bootstrap react-bootstrap react-icons`
* remove .git 
* `mkdir components`
* `cd components`
* `touch Header.jsx'
```javascript
import React from 'react'
import {Navbar,Nav,Container} from 'react-bootstrap'
import{FaShoppingCart,FaUser} from 'react-icons/fa'
const Header = () => {
  return (
    <Header>
      <Navbar bg="dark" variant='dark' expand="md" collapseOnSelect>
        <Container>
            <Navbar.Brand href="/">CndShop</Navbar.Brand>
            <Navbar.Toggle aria-controls='basic-navbar-nav'/>
            <Navbar.Collapse id="basic-navbar-nav">
                <Nav className='ms-auto'>
                    <Nav.Link href="/cart"><FaShoppingCart/>Cart</Nav.Link>
                    <Nav.Link href="/login"><FaUser/>Sign In</Nav.Link>
                </Nav>
            </Navbar.Collapse>
               
        </Container>
      </Navbar>
    </Header>
  )
}

export default Header

``` 

 