```typescript
import { Sorter, TInput } from './';

let data: TInput = [
	{ "id": 0, "label": "skill1", "parentIDs": [] },
	{ "id": 1, "label": "skill2", "parentIDs": [3] },
	{ "id": 2, "label": "skill3", "parentIDs": [0] },
	{ "id": 3, "label": "skill4", "parentIDs": [2, 0] },
	{ "id": 4, "label": "skill5", "parentIDs": [0, 3] },
	{ "id": 5, "label": "skill6", "parentIDs": [0] },
	{ "id": 6, "label": "skill7", "parentIDs": [] },
	{ "id": 7, "label": "skill8", "parentIDs": [0, 6] },
];

let sorter: Sorter = new Sorter(data);

sorter.calculatedTree.forEach(data => console.log(JSON.stringify(data)));
```