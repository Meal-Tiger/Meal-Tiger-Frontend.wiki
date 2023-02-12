All requests to the backend are executed asynchronously via fetch API and rendered upon receiving the server response.
For this purpose, asynchronous functions for data exchange with the backend are defined in the API wrapper.
These functions are used in React hooks developed for the project.

```
export async function getUser() {
	let res = await fetch(`${api_url}/user`, {
		headers: {
			'Authorization': `Bearer ${await getAccessToken()}`
		}
	});
	let error = null;
	let data = null;
	if (!res.ok) {
		error = await createError(res);
		data = getAnonUser(0);
	}
	else data = await res.json();

	return [data, error];
}

export function useGetUser(){
	const [error, setError] = useState(null);
	const [data, setData] = useState(null);

	useEffect(() => {
		getUser().then(([data, error]) => {
			setData(data);
			setError(error);
		});
	}, []);

	return [data, error];
}
```