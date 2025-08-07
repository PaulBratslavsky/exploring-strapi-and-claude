# Strapi 5 REST API Filtering Reference

## Overview

Strapi provides powerful filtering capabilities through its REST API. Filters allow you to query your content with precision, supporting complex operations and nested relationships.

## Basic Syntax

```
GET /api/:pluralApiId?filters[field][operator]=value
```

## Filtering Operators

### Comparison Operators

| Operator | Description | Example URL | Example qs |
|----------|-------------|-------------|------------|
| `$eq` | Equal | `?filters[name][$eq]=John` | `{ name: { $eq: 'John' } }` |
| `$ne` | Not equal | `?filters[status][$ne]=draft` | `{ status: { $ne: 'draft' } }` |
| `$lt` | Less than | `?filters[price][$lt]=100` | `{ price: { $lt: 100 } }` |
| `$lte` | Less than or equal | `?filters[price][$lte]=100` | `{ price: { $lte: 100 } }` |
| `$gt` | Greater than | `?filters[price][$gt]=50` | `{ price: { $gt: 50 } }` |
| `$gte` | Greater than or equal | `?filters[price][$gte]=50` | `{ price: { $gte: 50 } }` |

### String Operators

| Operator | Description | Example URL | Example qs |
|----------|-------------|-------------|------------|
| `$contains` | Contains (case-sensitive) | `?filters[title][$contains]=Strapi` | `{ title: { $contains: 'Strapi' } }` |
| `$containsi` | Contains (case-insensitive) | `?filters[title][$containsi]=strapi` | `{ title: { $containsi: 'strapi' } }` |
| `$startsWith` | Starts with | `?filters[slug][$startsWith]=blog` | `{ slug: { $startsWith: 'blog' } }` |
| `$startsWithi` | Starts with (case-insensitive) | `?filters[slug][$startsWithi]=BLOG` | `{ slug: { $startsWithi: 'BLOG' } }` |
| `$endsWith` | Ends with | `?filters[slug][$endsWith]=guide` | `{ slug: { $endsWith: 'guide' } }` |
| `$endsWithi` | Ends with (case-insensitive) | `?filters[slug][$endsWithi]=GUIDE` | `{ slug: { $endsWithi: 'GUIDE' } }` |

### Array and Null Operators

| Operator | Description | Example URL | Example qs |
|----------|-------------|-------------|------------|
| `$in` | Value in array | `?filters[category][$in][0]=tech&filters[category][$in][1]=news` | `{ category: { $in: ['tech', 'news'] } }` |
| `$notIn` | Value not in array | `?filters[status][$notIn][0]=draft&filters[status][$notIn][1]=archived` | `{ status: { $notIn: ['draft', 'archived'] } }` |
| `$null` | Is null | `?filters[publishedAt][$null]=true` | `{ publishedAt: { $null: true } }` |
| `$notNull` | Is not null | `?filters[publishedAt][$notNull]=true` | `{ publishedAt: { $notNull: true } }` |

### Range Operators

| Operator | Description | Example URL | Example qs |
|----------|-------------|-------------|------------|
| `$between` | Between two values | `?filters[price][$between][0]=10&filters[price][$between][1]=100` | `{ price: { $between: [10, 100] } }` |

## Logical Operators

### AND Operations

```javascript
// URL approach (implicit AND)
?filters[status][$eq]=published&filters[category][$eq]=tech

// qs approach (explicit AND)
import qs from 'qs';

const query = qs.stringify({
  filters: {
    $and: [
      { status: { $eq: 'published' } },
      { category: { $eq: 'tech' } },
      { publishedAt: { $notNull: true } }
    ]
  }
}, { encodeValuesOnly: true });
```

### OR Operations

```javascript
// OR can only be done with qs library
import qs from 'qs';

const query = qs.stringify({
  filters: {
    $or: [
      { category: { $eq: 'tech' } },
      { category: { $eq: 'tutorial' } },
      { tags: { $containsi: 'javascript' } }
    ]
  }
}, { encodeValuesOnly: true });
```

### Complex Nested Logic

```javascript
import qs from 'qs';

const query = qs.stringify({
  filters: {
    $and: [
      {
        $or: [
          { publishedAt: { $eq: '2024-01-01' } },
          { publishedAt: { $eq: '2024-01-02' } }
        ]
      },
      { author: { name: { $eq: 'John Doe' } } },
      { status: { $ne: 'draft' } }
    ]
  }
}, { encodeValuesOnly: true });
```

## Relation Filtering

### Simple Relation Filtering

```javascript
// Filter articles by author name
GET /api/articles?filters[author][name][$eq]=John Doe

// Using qs
const query = qs.stringify({
  filters: {
    author: {
      name: { $eq: 'John Doe' }
    }
  }
}, { encodeValuesOnly: true });
```

### Deep Relation Filtering

```javascript
// Filter restaurants by chef's restaurant ratings
GET /api/restaurants?filters[chef][restaurants][stars][$eq]=5

// Using qs
const query = qs.stringify({
  filters: {
    chef: {
      restaurants: {
        stars: { $eq: 5 }
      }
    }
  }
}, { encodeValuesOnly: true });
```

### Multiple Relation Conditions

```javascript
import qs from 'qs';

const query = qs.stringify({
  filters: {
    $and: [
      { author: { name: { $eq: 'John Doe' } } },
      { category: { slug: { $eq: 'technology' } } },
      { tags: { name: { $in: ['javascript', 'react'] } } }
    ]
  }
}, { encodeValuesOnly: true });
```

## Practical Examples

### Blog Article Filtering

```javascript
import qs from 'qs';

// Find published tech articles from the last month
const query = qs.stringify({
  filters: {
    $and: [
      { publishedAt: { $notNull: true } },
      { publishedAt: { $gte: '2024-01-01' } },
      { category: { slug: { $eq: 'technology' } } },
      {
        $or: [
          { title: { $containsi: 'javascript' } },
          { content: { $containsi: 'react' } }
        ]
      }
    ]
  }
}, { encodeValuesOnly: true });

const response = await fetch(`/api/articles?${query}`);
```

### E-commerce Product Filtering

```javascript
import qs from 'qs';

// Find available products in price range with specific features
const query = qs.stringify({
  filters: {
    $and: [
      { price: { $between: [50, 200] } },
      { stock: { $gt: 0 } },
      { status: { $eq: 'active' } },
      {
        $or: [
          { category: { name: { $eq: 'Electronics' } } },
          { category: { name: { $eq: 'Gadgets' } } }
        ]
      },
      { features: { name: { $in: ['wireless', 'bluetooth'] } } }
    ]
  }
}, { encodeValuesOnly: true });

const response = await fetch(`/api/products?${query}`);
```

### User Search and Filtering

```javascript
import qs from 'qs';

// Find active users with specific roles and recent activity
const query = qs.stringify({
  filters: {
    $and: [
      { confirmed: { $eq: true } },
      { blocked: { $eq: false } },
      {
        $or: [
          { username: { $containsi: searchTerm } },
          { email: { $containsi: searchTerm } }
        ]
      },
      { role: { name: { $in: ['Editor', 'Author'] } } },
      { lastLoginAt: { $gte: '2024-01-01' } }
    ]
  }
}, { encodeValuesOnly: true });

const response = await fetch(`/api/users?${query}`);
```

## TypeScript Integration

### Type-Safe Filter Building

```typescript
interface FilterBuilder<T> {
  eq?: T;
  ne?: T;
  lt?: T;
  lte?: T;
  gt?: T;
  gte?: T;
  in?: T[];
  notIn?: T[];
  contains?: string;
  containsi?: string;
  startsWith?: string;
  endsWith?: string;
  null?: boolean;
  notNull?: boolean;
  between?: [T, T];
}

interface StrapiFilter {
  [key: string]: FilterBuilder<any> | StrapiFilter | {
    $and?: StrapiFilter[];
    $or?: StrapiFilter[];
  };
}

const buildFilterQuery = (filters: StrapiFilter): string => {
  return qs.stringify({ filters }, { encodeValuesOnly: true });
};

// Usage
const filters: StrapiFilter = {
  $and: [
    { title: { containsi: 'strapi' } },
    { publishedAt: { notNull: true } },
    { author: { name: { eq: 'John' } } }
  ]
};

const query = buildFilterQuery(filters);
```

### Content Type Specific Filters

```typescript
interface ArticleFilters {
  title?: FilterBuilder<string>;
  content?: FilterBuilder<string>;
  publishedAt?: FilterBuilder<string>;
  author?: {
    name?: FilterBuilder<string>;
    email?: FilterBuilder<string>;
  };
  category?: {
    name?: FilterBuilder<string>;
    slug?: FilterBuilder<string>;
  };
}

const createArticleQuery = (filters: ArticleFilters) => {
  return qs.stringify({ filters }, { encodeValuesOnly: true });
};
```

## Performance Considerations

### Indexing Strategy

```javascript
// ❌ Avoid deep filtering without proper indexing
const query = qs.stringify({
  filters: {
    author: {
      profile: {
        company: {
          address: {
            city: { $eq: 'San Francisco' }
          }
        }
      }
    }
  }
});

// ✅ Better - Use direct relations or dedicated fields
const query = qs.stringify({
  filters: {
    authorCity: { $eq: 'San Francisco' } // Flatten commonly filtered fields
  }
});
```

### Query Optimization

```javascript
// ❌ Multiple separate requests
const techArticles = await fetch('/api/articles?filters[category][$eq]=tech');
const tutorialArticles = await fetch('/api/articles?filters[category][$eq]=tutorial');

// ✅ Single request with OR filter
const query = qs.stringify({
  filters: {
    category: {
      $in: ['tech', 'tutorial']
    }
  }
});
const articles = await fetch(`/api/articles?${query}`);
```

## Common Patterns

### Search Functionality

```javascript
const buildSearchQuery = (searchTerm: string) => {
  return qs.stringify({
    filters: {
      $or: [
        { title: { $containsi: searchTerm } },
        { content: { $containsi: searchTerm } },
        { author: { name: { $containsi: searchTerm } } },
        { tags: { name: { $containsi: searchTerm } } }
      ]
    }
  }, { encodeValuesOnly: true });
};
```

### Date Range Filtering

```javascript
const buildDateRangeQuery = (startDate: string, endDate: string) => {
  return qs.stringify({
    filters: {
      publishedAt: {
        $between: [startDate, endDate]
      }
    }
  }, { encodeValuesOnly: true });
};
```

### Category and Tag Filtering

```javascript
const buildCategoryTagQuery = (categories: string[], tags: string[]) => {
  const filters: any = {};
  
  if (categories.length > 0) {
    filters.category = { slug: { $in: categories } };
  }
  
  if (tags.length > 0) {
    filters.tags = { slug: { $in: tags } };
  }
  
  return qs.stringify({ filters }, { encodeValuesOnly: true });
};
```

## Best Practices

### 1. Use Query String Library

```javascript
// ❌ Manual URL building (error-prone)
const url = `/api/articles?filters[author][name][$eq]=${encodeURIComponent(authorName)}`;

// ✅ Use qs library
import qs from 'qs';
const query = qs.stringify({
  filters: {
    author: { name: { $eq: authorName } }
  }
}, { encodeValuesOnly: true });
```

### 2. Validate Filters

```typescript
const validateFilters = (filters: any): boolean => {
  // Implement validation logic
  if (filters.price?.between && filters.price.between.length !== 2) {
    return false;
  }
  return true;
};
```

### 3. Cache Complex Queries

```javascript
const queryCache = new Map();

const getCachedQuery = (filters: any) => {
  const key = JSON.stringify(filters);
  if (!queryCache.has(key)) {
    queryCache.set(key, qs.stringify({ filters }, { encodeValuesOnly: true }));
  }
  return queryCache.get(key);
};
```

### 4. Combine with Populate and Sort

```javascript
import qs from 'qs';

const query = qs.stringify({
  filters: {
    publishedAt: { $notNull: true }
  },
  populate: {
    author: { fields: ['name'] },
    category: { fields: ['name', 'slug'] }
  },
  sort: ['publishedAt:desc'],
  pagination: {
    page: 1,
    pageSize: 10
  }
}, { encodeValuesOnly: true });
```

## Important Notes

- **Case Sensitivity**: Use `i` suffix operators for case-insensitive operations
- **Performance**: Deep filtering can impact performance - consider database indexing
- **Validation**: Always validate filter parameters to prevent injection attacks
- **Caching**: Cache complex query strings for better performance
- **Documentation**: Document filter capabilities in your API documentation