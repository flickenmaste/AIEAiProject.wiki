**Seek**

    void Move(float a_deltaTime)
	{
		glm::vec3 dir = glm::normalize(currentNode->position - position);
		
		if (!reachedDestination)
			position = position + dir * speed * a_deltaTime;

**Arrive**

    float range = (0.5f * 0.5f);
    float range2 = (3.0f * 3.0f);
    float distance = glm::distance2(position, Pos2->position);
    if (distance <= range2)
        speed = 2.5f;
    else
	speed = 5.0f;