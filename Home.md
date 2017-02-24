## Welcome to the OptsApp wiki!
This is the first wiki page.
* Test 1
* Test 2
* Test 3
JS code snippet:
<pre>
`import C from '../constants'`
`import appReducer from './reducers'`
`import { createStore, applyMiddleware } from 'redux'`

`const consoleMessages = store => next => action => {`

	`let result`
	`console.groupCollapsed(`dispatch action => ${action.type}`)`
	`console.log('ski days', store.getState().allSkiDays.lenght)`
	`result = next(action)`

	`let { allSkiDays, goal, errors, resortNames } = store.getState()`
	`console.log(``

		`ski_days: ${allSkiDays.length}`
		`goal: ${goal}`
		`fetching: ${resortNames.fetching}`
		`suggestions: ${resortNames.suggestions}`
		`errors: ${errors.length}`
	``)`

	`console.groupEnd()`

	`return result`
`}`

`export default (initialState={}) => {`
	`//return createStore(appReducer, initialState)`
	`return applyMiddleware(consoleMessages) (createStore) (appReducer, initialState)`
`}`
</pre>
