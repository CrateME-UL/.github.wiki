# GET items

As a user, i can fetch all items in the inventory (all places combined) in a list with their name and their respective quantity with a unique id

<!-- **Headers**
## Request

- `<insert-property>: <insert type>` -> insert-description  -->

## Responses

`200 OK` -> succes

**Body**
```ts
[
  {
	  item_id: number,
	  item_name: string,
	  nb_of_items: number,
  }
]
```
<details>
<summary>Exemples</summary>

```ts
[
  {
	  item_id: 1,
	  item_name: "ballon",
	  nb_of_items: 1,
  }
]
```
```ts
[
  {
	  item_id: 1,
	  item_name: "ballon",
	  nb_of_items: 1,
  },
  {
	  item_id: 2,
	  item_name: "hammac",
	  nb_of_items: 2,
  }
]
```
```ts
[]
```
</details>

<!-- - `<inser error type with number>`: <insert error message>

**Body**
```ts
{
  error: "<insert error type>",
  description: string
}
```
 -->
# POST items